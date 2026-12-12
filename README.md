-- Services
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local Camera = workspace.CurrentCamera

-- Player
local LocalPlayer = Players.LocalPlayer

-- Cấu hình tên bóng & khoảng cách nhận diện khi đá
local BallNames = { "Basketball", "Football", "Ball", "SoccerBall" }
local KickDetectRadius = 18

-- Biến trạng thái
local Ball = nil
local LastOwnedBall = nil
local LastTouchTime = 0
local LastTeammateBall = nil
local LastTeammateTouchTime = 0
local AllowTeammateBall = true -- true: nhận cả bóng đồng đội | false: chỉ bóng của mình
local ControlActive = false
local Speed = 70
local MinSpeed = 10
local MaxSpeed = 350
local HeartbeatConn = nil
local SavedWalkSpeed = 16
local SavedJumpPower = 50

-- Dọn UI cũ nếu execute lại trên Xeno
local GuiParent = (gethui and gethui()) or CoreGui
local OldUI = GuiParent:FindFirstChild("ControlBallUI") or LocalPlayer:WaitForChild("PlayerGui"):FindFirstChild("ControlBallUI")
if OldUI then
    OldUI:Destroy()
end

-- Helper tạo bo góc & viền nhanh
local function AddCorner(parent, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = parent
    return c
end

local function AddStroke(parent, color, thickness, transparency)
    local s = Instance.new("UIStroke")
    s.Color = color
    s.Thickness = thickness or 1.5
    s.Transparency = transparency or 0
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = parent
    return s
end

-- Tạo ScreenGui
local ControlBallUI = Instance.new("ScreenGui")
ControlBallUI.Name = "ControlBallUI"
ControlBallUI.ResetOnSpawn = false
local ok = pcall(function()
    ControlBallUI.Parent = GuiParent
end)
if not ok then
    ControlBallUI.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

-- Khung chính (kéo thả được)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 276, 0, 184)
MainFrame.Position = UDim2.new(0.5, -138, 0.74, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(16, 18, 26)
MainFrame.BackgroundTransparency = 0.08
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Parent = ControlBallUI
AddCorner(MainFrame, 12)
local MainStroke = AddStroke(MainFrame, Color3.fromRGB(60, 70, 95), 1.5, 0.2)

-- Thanh tiêu đề
local TopBar = Instance.new("Frame")
TopBar.Name = "TopBar"
TopBar.Size = UDim2.new(1, 0, 0, 32)
TopBar.BackgroundColor3 = Color3.fromRGB(24, 27, 38)
TopBar.BorderSizePixel = 0
TopBar.Parent = MainFrame
AddCorner(TopBar, 12)

local TopBarFix = Instance.new("Frame")
TopBarFix.Size = UDim2.new(1, 0, 0, 10)
TopBarFix.Position = UDim2.new(0, 0, 1, -10)
TopBarFix.BackgroundColor3 = Color3.fromRGB(24, 27, 38)
TopBarFix.BorderSizePixel = 0
TopBarFix.Parent = TopBar

local StatusDot = Instance.new("Frame")
StatusDot.Size = UDim2.new(0, 9, 0, 9)
StatusDot.Position = UDim2.new(0, 12, 0.5, -4.5)
StatusDot.BackgroundColor3 = Color3.fromRGB(255, 75, 85)
StatusDot.BorderSizePixel = 0
StatusDot.Parent = TopBar
AddCorner(StatusDot, 99)

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, -60, 1, 0)
TitleLabel.Position = UDim2.new(0, 28, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.Text = "BALL CONTROLLER"
TitleLabel.TextColor3 = Color3.fromRGB(235, 240, 255)
TitleLabel.TextSize = 13
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Parent = TopBar

local KeyBadge = Instance.new("TextLabel")
KeyBadge.Size = UDim2.new(0, 28, 0, 18)
KeyBadge.Position = UDim2.new(1, -38, 0.5, -9)
KeyBadge.BackgroundColor3 = Color3.fromRGB(38, 43, 60)
KeyBadge.Font = Enum.Font.GothamBold
KeyBadge.Text = "F"
KeyBadge.TextColor3 = Color3.fromRGB(160, 180, 220)
KeyBadge.TextSize = 11
KeyBadge.Parent = TopBar
AddCorner(KeyBadge, 5)

-- Nút Bật / Tắt điều khiển
local ControlButton = Instance.new("TextButton")
ControlButton.Name = "ControlButton"
ControlButton.Size = UDim2.new(1, -24, 0, 34)
ControlButton.Position = UDim2.new(0, 12, 0, 40)
ControlButton.BackgroundColor3 = Color3.fromRGB(220, 55, 70)
ControlButton.AutoButtonColor = false
ControlButton.Font = Enum.Font.GothamBold
ControlButton.Text = "BẬT ĐIỀU KHIỂN  [F]"
ControlButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ControlButton.TextSize = 13
ControlButton.Parent = MainFrame
AddCorner(ControlButton, 8)

-- Nút bật/tắt lấy bóng đồng đội
local TeamModeButton = Instance.new("TextButton")
TeamModeButton.Name = "TeamModeButton"
TeamModeButton.Size = UDim2.new(1, -24, 0, 28)
TeamModeButton.Position = UDim2.new(0, 12, 0, 80)
TeamModeButton.BackgroundColor3 = Color3.fromRGB(34, 42, 62)
TeamModeButton.AutoButtonColor = false
TeamModeButton.Font = Enum.Font.GothamBold
TeamModeButton.Text = "NGUỒN BÓNG: MÌNH + ĐỒNG ĐỘI  [T]"
TeamModeButton.TextColor3 = Color3.fromRGB(110, 225, 255)
TeamModeButton.TextSize = 11
TeamModeButton.Parent = MainFrame
AddCorner(TeamModeButton, 7)
AddStroke(TeamModeButton, Color3.fromRGB(65, 85, 120), 1, 0.3)

-- Khu vực chỉnh tốc độ
local SpeedHeader = Instance.new("Frame")
SpeedHeader.Size = UDim2.new(1, -24, 0, 18)
SpeedHeader.Position = UDim2.new(0, 12, 0, 114)
SpeedHeader.BackgroundTransparency = 1
SpeedHeader.Parent = MainFrame

local SpeedTitle = Instance.new("TextLabel")
SpeedTitle.Size = UDim2.new(0.65, 0, 1, 0)
SpeedTitle.BackgroundTransparency = 1
SpeedTitle.Font = Enum.Font.GothamMedium
SpeedTitle.Text = "Tốc độ bóng (Z / X)"
SpeedTitle.TextColor3 = Color3.fromRGB(165, 175, 200)
SpeedTitle.TextSize = 12
SpeedTitle.TextXAlignment = Enum.TextXAlignment.Left
SpeedTitle.Parent = SpeedHeader

local SpeedValueLabel = Instance.new("TextLabel")
SpeedValueLabel.Size = UDim2.new(0.35, 0, 1, 0)
SpeedValueLabel.Position = UDim2.new(0.65, 0, 0, 0)
SpeedValueLabel.BackgroundTransparency = 1
SpeedValueLabel.Font = Enum.Font.GothamBold
SpeedValueLabel.Text = tostring(Speed)
SpeedValueLabel.TextColor3 = Color3.fromRGB(0, 200, 255)
SpeedValueLabel.TextSize = 13
SpeedValueLabel.TextXAlignment = Enum.TextXAlignment.Right
SpeedValueLabel.Parent = SpeedHeader

-- Thanh trượt tốc độ
local SliderTrack = Instance.new("Frame")
SliderTrack.Name = "SliderTrack"
SliderTrack.Size = UDim2.new(1, -24, 0, 8)
SliderTrack.Position = UDim2.new(0, 12, 0, 138)
SliderTrack.BackgroundColor3 = Color3.fromRGB(35, 40, 55)
SliderTrack.BorderSizePixel = 0
SliderTrack.Parent = MainFrame
AddCorner(SliderTrack, 99)

local SliderFill = Instance.new("Frame")
SliderFill.Size = UDim2.new(0.18, 0, 1, 0)
SliderFill.BackgroundColor3 = Color3.fromRGB(0, 185, 255)
SliderFill.BorderSizePixel = 0
SliderFill.Parent = SliderTrack
AddCorner(SliderFill, 99)

local SliderKnob = Instance.new("Frame")
SliderKnob.Size = UDim2.new(0, 16, 0, 16)
SliderKnob.AnchorPoint = Vector2.new(0.5, 0.5)
SliderKnob.Position = UDim2.new(0.18, 0, 0.5, 0)
SliderKnob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
SliderKnob.BorderSizePixel = 0
SliderKnob.Parent = SliderTrack
AddCorner(SliderKnob, 99)
AddStroke(SliderKnob, Color3.fromRGB(0, 185, 255), 2, 0)

-- Hướng dẫn phím
local HintLabel = Instance.new("TextLabel")
HintLabel.Size = UDim2.new(1, -24, 0, 16)
HintLabel.Position = UDim2.new(0, 12, 1, -20)
HintLabel.BackgroundTransparency = 1
HintLabel.Font = Enum.Font.Gotham
HintLabel.Text = "WASD: Lái bóng  •  E/Q: Lên/Xuống"
HintLabel.TextColor3 = Color3.fromRGB(115, 125, 150)
HintLabel.TextSize = 11
HintLabel.Parent = MainFrame

-- Kéo thả khung MainFrame
local WindowDragging = false
local DragStartPos = nil
local FrameStartPos = nil

TopBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        WindowDragging = true
        DragStartPos = input.Position
        FrameStartPos = MainFrame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if WindowDragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - DragStartPos
        MainFrame.Position = UDim2.new(
            FrameStartPos.X.Scale,
            FrameStartPos.X.Offset + delta.X,
            FrameStartPos.Y.Scale,
            FrameStartPos.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        WindowDragging = false
    end
end)

-- Cập nhật giao diện tốc độ
local function UpdateSpeedUI(newSpeed)
    Speed = math.clamp(math.floor(newSpeed), MinSpeed, MaxSpeed)
    SpeedValueLabel.Text = tostring(Speed)
    local ratio = math.clamp((Speed - MinSpeed) / (MaxSpeed - MinSpeed), 0, 1)
    SliderFill.Size = UDim2.new(ratio, 0, 1, 0)
    SliderKnob.Position = UDim2.new(ratio, 0, 0.5, 0)
end
UpdateSpeedUI(Speed)

-- Cập nhật nút chế độ nguồn bóng
local function UpdateTeamModeUI()
    if AllowTeammateBall then
        TeamModeButton.Text = "NGUỒN BÓNG: MÌNH + ĐỒNG ĐỘI  [T]"
        TeamModeButton.TextColor3 = Color3.fromRGB(110, 225, 255)
    else
        TeamModeButton.Text = "NGUỒN BÓNG: CHỈ BÓNG MÌNH  [T]"
        TeamModeButton.TextColor3 = Color3.fromRGB(255, 200, 100)
    end
end
UpdateTeamModeUI()

-- Hiệu ứng chuyển trạng thái UI
local function SetUIActiveState(active)
    local tweenInfo = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    if active then
        ControlButton.Text = "ĐANG ĐIỀU KHIỂN  [F]"
        TweenService:Create(ControlButton, tweenInfo, { BackgroundColor3 = Color3.fromRGB(0, 165, 240) }):Play()
        TweenService:Create(StatusDot, tweenInfo, { BackgroundColor3 = Color3.fromRGB(0, 235, 140) }):Play()
        TweenService:Create(MainStroke, tweenInfo, { Color = Color3.fromRGB(0, 175, 255), Transparency = 0 }):Play()
    else
        ControlButton.Text = "BẬT ĐIỀU KHIỂN  [F]"
        TweenService:Create(ControlButton, tweenInfo, { BackgroundColor3 = Color3.fromRGB(220, 55, 70) }):Play()
        TweenService:Create(StatusDot, tweenInfo, { BackgroundColor3 = Color3.fromRGB(255, 75, 85) }):Play()
        TweenService:Create(MainStroke, tweenInfo, { Color = Color3.fromRGB(60, 70, 95), Transparency = 0.2 }):Play()
    end
end

-- Kiểm tra object có phải là bóng không
local function ResolveBallPart(obj)
    if not obj then return nil end
    for _, targetName in ipairs(BallNames) do
        if obj.Name == targetName then
            if obj:IsA("BasePart") then
                return obj
            elseif obj:IsA("Model") then
                return obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")
            end
        end
    end
    return nil
end

-- Kiểm tra 1 player có phải đồng đội không
local function IsTeammate(plr)
    if not plr or plr == LocalPlayer then return false end
    if LocalPlayer.Team and plr.Team then
        return LocalPlayer.Team == plr.Team
    end
    return false
end

-- Tìm player tương ứng từ tên/UserId/ObjectValue
local function ResolvePlayerFromValue(val)
    if typeof(val) == "Instance" and val:IsA("Player") then
        return val
    end
    local str = tostring(val)
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr.Name == str or tostring(plr.UserId) == str then
            return plr
        end
    end
    return nil
end

-- Phân loại bóng: "self" (của mình), "teammate" (của đồng đội), hoặc nil
local function GetBallOwnershipType(ballPart)
    if not ballPart or not ballPart.Parent then return nil end

    -- 1. Kiểm tra Attribute / Value chỉ định người đá/sở hữu
    local parentObj = ballPart.Parent
    local ownerAttr = ballPart:GetAttribute("Owner") or ballPart:GetAttribute("LastHit") or ballPart:GetAttribute("Player")
        or (parentObj and (parentObj:GetAttribute("Owner") or parentObj:GetAttribute("LastHit") or parentObj:GetAttribute("Player")))
    if ownerAttr ~= nil then
        local plr = ResolvePlayerFromValue(ownerAttr)
        if plr == LocalPlayer then
            return "self"
        elseif AllowTeammateBall and IsTeammate(plr) then
            return "teammate"
        end
    end

    for _, child in ipairs(ballPart:GetChildren()) do
        if child:IsA("ObjectValue") and child.Value then
            local plr = ResolvePlayerFromValue(child.Value)
            if plr == LocalPlayer then
                return "self"
            elseif AllowTeammateBall and IsTeammate(plr) then
                return "teammate"
            end
        elseif child:IsA("StringValue") then
            local plr = ResolvePlayerFromValue(child.Value)
            if plr == LocalPlayer then
                return "self"
            elseif AllowTeammateBall and IsTeammate(plr) then
                return "teammate"
            end
        end
    end

    -- 2. Kiểm tra lần chạm bóng gần nhất của bản thân
    if LastOwnedBall == ballPart and (os.clock() - LastTouchTime) <= 8 then
        return "self"
    end

    -- 3. Kiểm tra lần chạm bóng gần nhất của đồng đội
    if AllowTeammateBall and LastTeammateBall == ballPart and (os.clock() - LastTeammateTouchTime) <= 8 then
        return "teammate"
    end

    -- 4. Dự phòng theo NetworkOwner (nếu client đang giữ network owner của bóng)
    if typeof(isnetworkowner) == "function" then
        local okNet, owned = pcall(isnetworkowner, ballPart)
        if okNet and owned then
            if AllowTeammateBall then
                return "teammate"
            else
                return "self"
            end
        end
    end

    return nil
end

-- Gắn sự kiện chạm bóng cho một nhân vật (của mình hoặc đồng đội)
local BoundCharacters = {}
local function BindCharacterTouch(plr, char)
    if not char or BoundCharacters[char] then return end
    BoundCharacters[char] = true

    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Touched:Connect(function(hit)
                local b = ResolveBallPart(hit) or ResolveBallPart(hit.Parent)
                if not b then return end

                if plr == LocalPlayer then
                    LastOwnedBall = b
                    LastTouchTime = os.clock()
                elseif IsTeammate(plr) then
                    LastTeammateBall = b
                    LastTeammateTouchTime = os.clock()
                end
            end)
        end
    end
end

local function HookPlayer(plr)
    if plr.Character then
        BindCharacterTouch(plr, plr.Character)
    end
    plr.CharacterAdded:Connect(function(char)
        BindCharacterTouch(plr, char)
    end)
end

for _, plr in ipairs(Players:GetPlayers()) do
    HookPlayer(plr)
end
Players.PlayerAdded:Connect(HookPlayer)

-- Tìm quả bóng hợp lệ (ưu tiên bóng của mình, sau đó đến bóng đồng đội nếu bật)
local function FindTargetBall()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")

    -- Ưu tiên bóng của mình vừa chạm
    if LastOwnedBall and LastOwnedBall.Parent and GetBallOwnershipType(LastOwnedBall) == "self" then
        return LastOwnedBall
    end

    local bestSelfBall = nil
    local shortestSelfDist = math.huge
    local bestMateBall = nil
    local shortestMateDist = math.huge

    for _, obj in ipairs(workspace:GetDescendants()) do
        local b = ResolveBallPart(obj)
        if b then
            local ownerType = GetBallOwnershipType(b)
            local dist = hrp and (b.Position - hrp.Position).Magnitude or 0
            if ownerType == "self" and dist < shortestSelfDist then
                shortestSelfDist = dist
                bestSelfBall = b
            elseif ownerType == "teammate" and dist < shortestMateDist then
                shortestMateDist = dist
                bestMateBall = b
            end
        end
    end

    if bestSelfBall then
        return bestSelfBall
    end

    -- Nếu bật chế độ đồng đội, kiểm tra bóng đồng đội vừa chạm gần nhất
    if AllowTeammateBall then
        if LastTeammateBall and LastTeammateBall.Parent and (os.clock() - LastTeammateTouchTime) <= 10 then
            return LastTeammateBall
        end
        if bestMateBall then
            return bestMateBall
        end
    end

    -- Dự phòng: bóng đang bay gần chân mình vừa đá
    if hrp then
        for _, obj in ipairs(workspace:GetDescendants()) do
            local b = ResolveBallPart(obj)
            if b then
                local dist = (b.Position - hrp.Position).Magnitude
                if dist <= KickDetectRadius and b.AssemblyLinearVelocity.Magnitude > 5 then
                    return b
                end
            end
        end
    end

    return nil
end

-- Khóa / mở di chuyển nhân vật
local function SetCharacterFreeze(freeze)
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return end

    if freeze then
        SavedWalkSpeed = hum.WalkSpeed > 0 and hum.WalkSpeed or 16
        SavedJumpPower = hum.JumpPower > 0 and hum.JumpPower or 50
        hum.WalkSpeed = 0
        hum.JumpPower = 0
    else
        hum.WalkSpeed = SavedWalkSpeed
        hum.JumpPower = SavedJumpPower
    end
end

-- Tắt điều khiển
local function DisableControl()
    ControlActive = false
    if HeartbeatConn then
        HeartbeatConn:Disconnect()
        HeartbeatConn = nil
    end

    SetCharacterFreeze(false)

    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then
        Camera.CameraSubject = hum
    end

    SetUIActiveState(false)

    if Ball and Ball.Parent then
        local bv = Ball:FindFirstChild("ControlBV")
        if bv then bv:Destroy() end
    end
end

-- Tính hướng di chuyển từ WASD + E/Q
local function GetWASDDirection()
    if UserInputService:GetFocusedTextBox() then
        return Vector3.zero
    end

    local camCF = Camera.CFrame
    local forward = camCF.LookVector
    local right = camCF.RightVector
    local moveVec = Vector3.zero

    if UserInputService:IsKeyDown(Enum.KeyCode.W) then
        moveVec += forward
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.S) then
        moveVec -= forward
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.D) then
        moveVec += right
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.A) then
        moveVec -= right
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.E) then
        moveVec += Vector3.new(0, 1, 0)
    end
    if UserInputService:IsKeyDown(Enum.KeyCode.Q) then
        moveVec -= Vector3.new(0, 1, 0)
    end

    if moveVec.Magnitude > 0 then
        return moveVec.Unit
    end
    return Vector3.zero
end

-- Bật / tắt điều khiển
local function ToggleControlBall()
    if ControlActive then
        DisableControl()
        return
    end

    Ball = FindTargetBall()
    if not Ball then
        ControlButton.Text = "CHƯA CÓ BÓNG HỢP LỆ!"
        task.delay(1.2, function()
            if not ControlActive then
                ControlButton.Text = "BẬT ĐIỀU KHIỂN  [F]"
            end
        end)
        return
    end

    ControlActive = true
    SetCharacterFreeze(true)
    Camera.CameraSubject = Ball
    SetUIActiveState(true)

    local oldBV = Ball:FindFirstChild("ControlBV")
    if oldBV then oldBV:Destroy() end

    local BodyVelocity = Instance.new("BodyVelocity")
    BodyVelocity.Name = "ControlBV"
    BodyVelocity.MaxForce = Vector3.new(1e6, 1e6, 1e6)
    BodyVelocity.Velocity = Vector3.zero
    BodyVelocity.Parent = Ball

    HeartbeatConn = RunService.Heartbeat:Connect(function()
        if not ControlActive or not Ball or not Ball.Parent then
            DisableControl()
            return
        end

        local dir = GetWASDDirection()
        BodyVelocity.Velocity = dir * Speed
    end)
end

local function ToggleTeamMode()
    AllowTeammateBall = not AllowTeammateBall
    UpdateTeamModeUI()
end

-- Phím tắt
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F then
        ToggleControlBall()
    elseif input.KeyCode == Enum.KeyCode.T then
        ToggleTeamMode()
    elseif input.KeyCode == Enum.KeyCode.Z then
        UpdateSpeedUI(Speed - 10)
    elseif input.KeyCode == Enum.KeyCode.X then
        UpdateSpeedUI(Speed + 10)
    end
end)

-- Kéo thanh trượt tốc độ
local SliderDragging = false
local function StartSliderDrag(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        SliderDragging = true
    end
end

SliderTrack.InputBegan:Connect(StartSliderDrag)
SliderKnob.InputBegan:Connect(StartSliderDrag)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        SliderDragging = false
    end
end)

RunService.RenderStepped:Connect(function()
    if SliderDragging then
        local MouseX = UserInputService:GetMouseLocation().X
        local MinX = SliderTrack.AbsolutePosition.X
        local MaxX = MinX + SliderTrack.AbsoluteSize.X
        local RelativeX = math.clamp((MouseX - MinX) / (MaxX - MinX), 0, 1)
        UpdateSpeedUI(MinSpeed + RelativeX * (MaxSpeed - MinSpeed))
    end
end)

ControlButton.MouseButton1Click:Connect(ToggleControlBall)
TeamModeButton.MouseButton1Click:Connect(ToggleTeamMode)
