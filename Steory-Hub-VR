--==================================================
-- STEORY HUB VR V2
-- MOBILE VR SYSTEM - R15
-- LOCAL ARM VISIBILITY FIX
--==================================================

local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local RENDER_NAME = "SteoryHubVR_LocalUpdate"

--==================================================
-- CONFIGURAÇÕES
--==================================================

local CFG = {
    SendRate = 1 / 30,
    Smoothness = 16,

    ChestHeight = 0.65,
    ChestForward = 0.10,

    ArmWidth = 0.80,
    ArmHeight = 0,
    ArmDepth = 0,

    HandReach = 1.3,
    MaxReach = 3.5,

    HeadHeight = 2,
    HeadSmoothness = 14,

    Enabled = false,
    HUD = true
}

--==================================================
-- LIMPEZA ANTERIOR
--==================================================

if shared.SteoryHub_Cleanup then
    pcall(shared.SteoryHub_Cleanup)
end

local connections = {}

local function bind(signal, callback)
    local connection = signal:Connect(callback)
    table.insert(connections, connection)
    return connection
end

--==================================================
-- REMOTE
--==================================================

local remote

task.spawn(function()
    local success, result = pcall(function()
        local model = RS:WaitForChild("NexusVRCharacterModel", 8)
        if not model then return nil end

        local update = model:WaitForChild("UpdateInputs", 8)
        if not update then return nil end

        local ready = model:FindFirstChild("ReplicationReady")

        if ready then
            ready:FireServer()
        end

        return update
    end)

    if success then
        remote = result
    end
end)

--==================================================
-- ESTADO
--==================================================

local character
local humanoid
local root

local joints = {
    Left = nil,
    Right = nil,
    Neck = nil
}

local originalTransforms = {}
local headSmooth

local function smoothAlpha(speed, dt)
    return 1 - math.exp(-speed * dt)
end

local function smoothVector(current, target, speed, dt)
    return current:Lerp(target, smoothAlpha(speed, dt))
end

local function smoothRotation(current, target, speed, dt)
    return current:Lerp(target, smoothAlpha(speed, dt))
end

--==================================================
-- MÃOS
--==================================================

local function createHand(sign)
    return {
        sign = sign,
        pos = Vector3.new(sign * 0.8, 0.65, 0.1),
        target = Vector3.new(sign * 0.8, 0.65, 0.1),
        dir = Vector3.new(0, -1, 0),
        cf = CFrame.new()
    }
end

local hands = {
    Left = createHand(-1),
    Right = createHand(1)
}

local leftDelta = Vector2.zero
local rightDelta = Vector2.zero

--==================================================
-- PERSONAGEM E ARTICULAÇÕES
--==================================================

local function findJoint(char, names)
    for _, name in ipairs(names) do
        local joint = char:FindFirstChild(name, true)

        if joint and joint:IsA("Motor6D") then
            return joint
        end
    end
end

local function setupCharacter(char)
    character = char

    humanoid = char:WaitForChild("Humanoid")
    root = char:WaitForChild("HumanoidRootPart")

    joints.Left = findJoint(char, {
        "LeftShoulder",
        "Left Shoulder"
    })

    joints.Right = findJoint(char, {
        "RightShoulder",
        "Right Shoulder"
    })

    joints.Neck = findJoint(char, {
        "Neck"
    })

    originalTransforms = {}

    for _, joint in pairs(joints) do
        if joint then
            originalTransforms[joint] = joint.Transform
        end
    end

    headSmooth = nil

    hands.Left.pos = Vector3.new(-0.8, 0.65, 0.1)
    hands.Right.pos = Vector3.new(0.8, 0.65, 0.1)

    hands.Left.target = hands.Left.pos
    hands.Right.target = hands.Right.pos
end

bind(player.CharacterAdded, setupCharacter)

if player.Character then
    setupCharacter(player.Character)
end

--==================================================
-- INTERFACE
--==================================================

local oldGui = playerGui:FindFirstChild("SteoryHubVR")

if oldGui then
    oldGui:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "SteoryHubVR"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = playerGui

local panel = Instance.new("Frame")
panel.Size = UDim2.fromOffset(190, 105)
panel.Position = UDim2.new(0, 15, 0, 80)
panel.BackgroundColor3 = Color3.fromRGB(15, 18, 25)
panel.BorderSizePixel = 0
panel.Active = true
panel.Draggable = true
panel.Parent = gui

Instance.new("UICorner", panel).CornerRadius =
    UDim.new(0, 12)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundTransparency = 1
title.Text = "STEORY HUB VR V2"
title.TextColor3 = Color3.fromRGB(0, 200, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 13
title.Parent = panel

local toggle = Instance.new("TextButton")
toggle.Size = UDim2.new(0.9, 0, 0, 48)
toggle.Position = UDim2.new(0.05, 0, 0, 43)
toggle.BackgroundColor3 = Color3.fromRGB(150, 40, 40)
toggle.Text = "LIGAR VR"
toggle.TextColor3 = Color3.new(1, 1, 1)
toggle.Font = Enum.Font.GothamBold
toggle.TextSize = 14
toggle.Parent = panel

Instance.new("UICorner", toggle).CornerRadius =
    UDim.new(0, 8)

--==================================================
-- JOYSTICKS
--==================================================

local joystickGui = Instance.new("Frame")
joystickGui.Size = UDim2.fromScale(1, 1)
joystickGui.BackgroundTransparency = 1
joystickGui.Visible = false
joystickGui.Parent = gui

local function createJoystick(x, labelText)
    local base = Instance.new("Frame")
    base.Size = UDim2.fromOffset(120, 120)
    base.Position = UDim2.new(x, 0, 0.58, 0)
    base.AnchorPoint = Vector2.new(0.5, 0.5)
    base.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    base.BackgroundTransparency = 0.35
    base.Active = true
    base.Parent = joystickGui

    Instance.new("UICorner", base).CornerRadius =
        UDim.new(1, 0)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.fromScale(1, 1)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.new(1, 1, 1)
    label.Font = Enum.Font.GothamBold
    label.TextSize = 12
    label.Active = false
    label.Parent = base

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(45, 45)
    knob.Position = UDim2.fromScale(0.5, 0.5)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
    knob.Active = false
    knob.Parent = base

    Instance.new("UICorner", knob).CornerRadius =
        UDim.new(1, 0)

    return base, knob
end

local leftBase, leftKnob =
    createJoystick(0.18, "MÃO ESQ")

local rightBase, rightKnob =
    createJoystick(0.82, "MÃO DIR")

--==================================================
-- ENTRADA DOS JOYSTICKS
--==================================================

local activeTouches = {
    Left = nil,
    Right = nil
}

local function resetJoystick(side)
    if side == "Left" then
        leftDelta = Vector2.zero
        leftKnob.Position = UDim2.fromScale(0.5, 0.5)
    else
        rightDelta = Vector2.zero
        rightKnob.Position = UDim2.fromScale(0.5, 0.5)
    end
end

local function isInsideJoystick(position, base)
    local p = base.AbsolutePosition
    local s = base.AbsoluteSize

    return position.X >= p.X
        and position.X <= p.X + s.X
        and position.Y >= p.Y
        and position.Y <= p.Y + s.Y
end

local function updateJoystick(input, side, base, knob)
    local center = base.AbsolutePosition +
        base.AbsoluteSize / 2

    local difference =
        Vector2.new(input.Position.X, input.Position.Y)
        - center

    local radius = 45

    if difference.Magnitude > radius then
        difference = difference.Unit * radius
    end

    knob.Position = UDim2.new(
        0.5, difference.X,
        0.5, difference.Y
    )

    if side == "Left" then
        leftDelta = difference / radius
    else
        rightDelta = difference / radius
    end
end

bind(UIS.InputBegan, function(input)
    if not CFG.Enabled then return end
    if input.UserInputType ~= Enum.UserInputType.Touch then return end

    local position = Vector2.new(
        input.Position.X,
        input.Position.Y
    )

    if isInsideJoystick(position, leftBase) then
        if not activeTouches.Left then
            activeTouches.Left = input

            pcall(function()
                input:Capture()
            end)

            updateJoystick(input, "Left", leftBase, leftKnob)
        end

    elseif isInsideJoystick(position, rightBase) then
        if not activeTouches.Right then
            activeTouches.Right = input

            pcall(function()
                input:Capture()
            end)

            updateJoystick(input, "Right", rightBase, rightKnob)
        end
    end
end)

bind(UIS.InputChanged, function(input)
    if not CFG.Enabled then return end

    if input == activeTouches.Left then
        updateJoystick(input, "Left", leftBase, leftKnob)

    elseif input == activeTouches.Right then
        updateJoystick(input, "Right", rightBase, rightKnob)
    end
end)

bind(UIS.InputEnded, function(input)
    if input == activeTouches.Left then
        activeTouches.Left = nil
        resetJoystick("Left")

    elseif input == activeTouches.Right then
        activeTouches.Right = nil
        resetJoystick("Right")
    end
end)

--==================================================
-- INDICADORES
--==================================================

local function createMarker(color, letter)
    local marker = Instance.new("Frame")
    marker.Size = UDim2.fromOffset(18, 18)
    marker.AnchorPoint = Vector2.new(0.5, 0.5)
    marker.BackgroundColor3 = color
    marker.Visible = false
    marker.Parent = gui

    Instance.new("UICorner", marker).CornerRadius =
        UDim.new(1, 0)

    local text = Instance.new("TextLabel")
    text.Size = UDim2.fromScale(1, 1)
    text.BackgroundTransparency = 1
    text.Text = letter
    text.TextColor3 = Color3.new(1, 1, 1)
    text.Font = Enum.Font.GothamBold
    text.TextSize = 11
    text.Parent = marker

    return marker
end

local markerL = createMarker(
    Color3.fromRGB(255, 70, 70), "E"
)

local markerR = createMarker(
    Color3.fromRGB(70, 140, 255), "D"
)

--==================================================
-- ARTICULAÇÕES
--==================================================

local function rotationBetween(from, to)
    local dot = math.clamp(from:Dot(to), -1, 1)
    local axis = from:Cross(to)

    if axis.Magnitude < 0.0001 then
        if dot > 0 then
            return CFrame.identity
        end

        return CFrame.Angles(math.pi, 0, 0)
    end

    return CFrame.fromAxisAngle(
        axis.Unit,
        math.acos(dot)
    )
end

local DOWN = Vector3.new(0, -1, 0)

local function applyShoulder(joint, direction)
    if not joint or not joint.Parent then return end
    if not joint.Part0 then return end

    local original = originalTransforms[joint] or CFrame.identity

    local shoulderCF = joint.Part0.CFrame * joint.C0

    local localDirection =
        shoulderCF:VectorToObjectSpace(direction)

    if localDirection.Magnitude < 0.001 then return end

    local rotation = rotationBetween(
        DOWN,
        localDirection.Unit
    )

    joint.Transform = original * rotation
end

--==================================================
-- POSIÇÃO DAS MÃOS
--==================================================

local function updateHands(rootCF, camera, dt)
    local chest = rootCF.Position
        + rootCF.UpVector * CFG.ChestHeight
        + rootCF.LookVector * CFG.ChestForward

    local function calculateTarget(side, delta)
        local sign = side == "Left" and -1 or 1

        local offset = Vector3.new(
            sign * CFG.ArmWidth + delta.X * CFG.HandReach,
            CFG.ArmHeight - delta.Y * CFG.HandReach,
            CFG.ArmDepth
        )

        local worldOffset =
            camera.CFrame:VectorToWorldSpace(offset)

        local worldPosition = chest + worldOffset

        local localPosition =
            rootCF:PointToObjectSpace(worldPosition)

        if localPosition.Magnitude > CFG.MaxReach then
            localPosition =
                localPosition.Unit * CFG.MaxReach
        end

        return localPosition
    end

    hands.Left.target =
        calculateTarget("Left", leftDelta)

    hands.Right.target =
        calculateTarget("Right", rightDelta)

    for _, hand in pairs(hands) do
        hand.pos = smoothVector(
            hand.pos,
            hand.target,
            CFG.Smoothness,
            dt
        )

        local shoulder = Vector3.new(
            hand.sign * CFG.ArmWidth,
            CFG.ChestHeight,
            0
        )

        local direction = hand.pos - shoulder

        if direction.Magnitude > 0.001 then
            hand.dir = direction.Unit
        end

        hand.cf = CFrame.lookAt(
            hand.pos,
            hand.pos + hand.dir
        )
    end
end

--==================================================
-- CABEÇA
--==================================================

local function updateHead(rootCF, camera, dt)
    local headPosition =
        rootCF.Position +
        Vector3.new(0, CFG.HeadHeight, 0)

    local target =
        CFrame.new(headPosition) * camera.CFrame.Rotation

    if headSmooth then
        headSmooth = smoothRotation(
            headSmooth,
            target,
            CFG.HeadSmoothness,
            dt
        )
    else
        headSmooth = target
    end

    local neck = joints.Neck

    if neck and neck.Parent and neck.Part0 then
        local original =
            originalTransforms[neck] or CFrame.identity

        local localRotation =
            neck.Part0.CFrame.Rotation:Inverse()
            * headSmooth.Rotation

        neck.Transform = original * localRotation
    end
end

--==================================================
-- ATUALIZAÇÃO LOCAL E SERVIDOR
--==================================================

local lastSend = 0

local function updateVR(dt)
    if not CFG.Enabled then return end
    if not character or not root or not humanoid then return end
    if humanoid.Health <= 0 then return end

    local camera = workspace.CurrentCamera
    if not camera then return end

    dt = math.min(dt, 0.05)

    local rootCF = root.CFrame

    updateHands(rootCF, camera, dt)
    updateHead(rootCF, camera, dt)

    -- Atualiza os braços localmente
    applyShoulder(
        joints.Left,
        rootCF:VectorToWorldSpace(hands.Left.dir)
    )

    applyShoulder(
        joints.Right,
        rootCF:VectorToWorldSpace(hands.Right.dir)
    )

    -- Envia a posição para os outros jogadores
    local now = os.clock()

    if remote and now - lastSend >= CFG.SendRate then
        lastSend = now

        remote:FireServer(
            headSmooth,
            rootCF * hands.Left.cf,
            rootCF * hands.Right.cf
        )
    end

    if CFG.HUD then
        local pL, visibleL = camera:WorldToViewportPoint(
            rootCF:PointToWorldSpace(hands.Left.pos)
        )

        local pR, visibleR = camera:WorldToViewportPoint(
            rootCF:PointToWorldSpace(hands.Right.pos)
        )

        markerL.Visible = visibleL
        markerR.Visible = visibleR

        markerL.Position = UDim2.fromOffset(pL.X, pL.Y)
        markerR.Position = UDim2.fromOffset(pR.X, pR.Y)
    end
end

--==================================================
-- LIGAR / DESLIGAR
--==================================================

local function setVR(enabled)
    CFG.Enabled = enabled
    joystickGui.Visible = enabled

    toggle.Text = enabled and "DESLIGAR VR" or "LIGAR VR"

    toggle.BackgroundColor3 = enabled
        and Color3.fromRGB(40, 150, 65)
        or Color3.fromRGB(150, 40, 40)

    if not enabled then
        resetJoystick("Left")
        resetJoystick("Right")

        activeTouches.Left = nil
        activeTouches.Right = nil

        markerL.Visible = false
        markerR.Visible = false

        for joint, original in pairs(originalTransforms) do
            if joint and joint.Parent then
                joint.Transform = original
            end
        end

        headSmooth = nil
    end
end

bind(toggle.Activated, function()
    setVR(not CFG.Enabled)
end)

--==================================================
-- RENDER LOCAL
--==================================================

RunService:BindToRenderStep(
    RENDER_NAME,
    Enum.RenderPriority.Character.Value + 1,
    updateVR
)

--==================================================
-- LIMPEZA
--==================================================

shared.SteoryHub_Cleanup = function()
    setVR(false)

    RunService:UnbindFromRenderStep(RENDER_NAME)

    for _, connection in ipairs(connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end

    if gui then
        gui:Destroy()
    end

    shared.SteoryHub_Cleanup = nil
end

print("STEORY HUB VR V2 carregado!")
