--[[
PAPAI GALO HUB — Admin GUI (legítimo) para o seu próprio jogo (SEM exploit)
Funciona sem executores, sem key, e só para donos/autorizados (whitelist por UserId).
Estrutura sugerida no Explorer:

ReplicatedStorage
  └─ RemoteEvent "AdminAction"
ServerStorage
  └─ Folder "AdminItems" (opcional, coloque ferramentas que deseja dar)
Workspace
  └─ Folder "AdminTeleports" (opcional, parts de referência para teleporte)
StarterPlayer
  └─ StarterPlayerScripts
       └─ LocalScript "AdminClient"
ServerScriptService
  └─ Script "AdminServer"

Cole cada script nas seções indicadas abaixo.
]]

---------------------------------------------------------------------
-- ServerScriptService/Script: "AdminServer"
---------------------------------------------------------------------

--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local ServerStorage = game:GetService("ServerStorage")

-- Crie um RemoteEvent chamado AdminAction dentro de ReplicatedStorage
local AdminEvent: RemoteEvent = (
    ReplicatedStorage:FindFirstChild("AdminAction")
    or Instance.new("RemoteEvent")
)
AdminEvent.Name = "AdminAction"
AdminEvent.Parent = ReplicatedStorage

-- Substitua pelos seus IDs de usuário Roblox (números).
-- Para adicionar mais: [123]=true, [456]=true, etc.
local ALLOWED: {[number]: boolean} = {
    [12345678] = true, -- SEU USERID AQUI
}

local function isAllowed(player: Player): boolean
    return ALLOWED[player.UserId] == true
end

local function getCharacter(player: Player)
    local char = player.Character or player.CharacterAdded:Wait()
    local hum: Humanoid? = char:FindFirstChildOfClass("Humanoid")
    return char, hum
end

-- Ações seguras do servidor
local ACTIONS = {}

ACTIONS.setSpeed = function(player: Player, data)
    local speed = tonumber(data and data.speed) or 16
    local _, hum = getCharacter(player)
    if hum then hum.WalkSpeed = math.clamp(speed, 4, 200) end
end

ACTIONS.setJump = function(player: Player, data)
    local power = tonumber(data and data.power) or 50
    local _, hum = getCharacter(player)
    if hum then hum.JumpPower = math.clamp(power, 25, 300) end
end

ACTIONS.tpNamed = function(player: Player, data)
    local name = tostring(data and data.name or "")
    if name == "" then return end
    local folder = workspace:FindFirstChild("AdminTeleports")
    if not folder then return end
    local target = folder:FindFirstChild(name)
    if not target or not target:IsA("BasePart") then return end
    local char, _ = getCharacter(player)
    local hrp: BasePart? = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then hrp.CFrame = target.CFrame + Vector3.new(0, 3, 0) end
end

ACTIONS.giveTool = function(player: Player, data)
    local toolName = tostring(data and data.toolName or "")
    if toolName == "" then return end
    local bag = ServerStorage:FindFirstChild("AdminItems")
    if not bag then return end
    local tool = bag:FindFirstChild(toolName)
    if tool and tool:IsA("Tool") then
        local backpack = player:FindFirstChildOfClass("Backpack")
        if backpack then tool:Clone().Parent = backpack end
    end
end

ACTIONS.godmode = function(player: Player, _)
    local char, hum = getCharacter(player)
    if hum then
        hum.MaxHealth = 1e9
        hum.Health = 1e9
        char.DescendantAdded:Connect(function(obj)
            if obj:IsA("Humanoid") then
                obj.MaxHealth = 1e9
                obj.Health = 1e9
            end
        end)
    end
end

ACTIONS.killme = function(player: Player, _)
    local _, hum = getCharacter(player)
    if hum then hum.Health = 0 end
end

ACTIONS.toggleBright = function(player: Player, _)
    local Lighting = game:GetService("Lighting")
    Lighting.Brightness = (Lighting.Brightness >= 2) and 1 or 3
end

AdminEvent.OnServerEvent:Connect(function(player: Player, payload)
    if not isAllowed(player) then return end
    local cmd = payload and payload.cmd
    local data = payload and payload.data or {}
    local fn = ACTIONS[cmd]
    if typeof(cmd) == "string" and typeof(data) == "table" and typeof(fn) == "function" then
        pcall(function() fn(player, data) end)
    end
end)

print("[PAPAI GALO HUB][Server] Pronto. Somente UserIds permitidos podem usar o menu.")

---------------------------------------------------------------------
-- StarterPlayerScripts/LocalScript: "AdminClient"
---------------------------------------------------------------------

--!strict
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local AdminEvent: RemoteEvent = ReplicatedStorage:WaitForChild("AdminAction")

-- UI
local screen = Instance.new("ScreenGui")
screen.Name = "PapaiGaloHub"
screen.ResetOnSpawn = false
screen.IgnoreGuiInset = true
screen.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.AnchorPoint = Vector2.new(0,0)
frame.Position = UDim2.fromOffset(24, 80)
frame.Size = UDim2.fromOffset(320, 360)
frame.BackgroundTransparency = 0.15
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 27)
frame.BorderSizePixel = 0
frame.Visible = false
frame.Parent = screen

local corner = Instance.new("UICorner", frame); corner.CornerRadius = UDim.new(0, 12)
local padding = Instance.new("UIPadding", frame); padding.PaddingTop = UDim.new(0,12); padding.PaddingLeft = UDim.new(0,12); padding.PaddingRight = UDim.new(0,12); padding.PaddingBottom = UDim.new(0,12)

-- Título
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.fromOffset(296, 28)
title.Position = UDim2.fromOffset(12, 8)
title.BackgroundTransparency = 1
title.Text = "PAPAI GALO HUB"
title.Font = Enum.Font.GothamBold
title.TextScaled = true
title.TextColor3 = Color3.fromRGB(245,245,245)
title.Parent = frame

local line = Instance.new("Frame")
line.Size = UDim2.new(1, -24, 0, 2)
line.Position = UDim2.fromOffset(12, 44)
line.BackgroundColor3 = Color3.fromRGB(60,60,66)
line.BorderSizePixel = 0
line.Parent = frame

-- Conteúdo
local content = Instance.new("Frame")
content.Name = "Content"
content.Position = UDim2.fromOffset(12, 56)
content.Size = UDim2.new(1, -24, 1, -68)
content.BackgroundTransparency = 1
content.Parent = frame

-- Helper UI
local function makeButton(text, y)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 34)
    b.Position = UDim2.fromOffset(0, y)
    b.Text = text
    b.Font = Enum.Font.Gotham
    b.TextScaled = true
    b.BackgroundColor3 = Color3.fromRGB(40,40,46)
    b.AutoButtonColor = true
    b.TextColor3 = Color3.fromRGB(235,235,235)
    local c = Instance.new("UICorner", b); c.CornerRadius = UDim.new(0,10)
    b.Parent = content
    return b
end

local speedB = makeButton("Velocidade 32", 0)
local jumpB  = makeButton("Pulo 100", 40)
local tpB    = makeButton("Teleporte: PontoA", 80)
local toolB  = makeButton("Dar Tool: AdminSword", 120)
local godB   = makeButton("Godmode", 160)
local killB  = makeButton("Reset (Kill)", 200)
local brightB= makeButton("Alternar Brilho", 240)

-- Envio seguro
local function send(cmd, data)
    AdminEvent:FireServer({cmd = cmd, data = data or {}})
end

speedB.MouseButton1Click:Connect(function()
    send("setSpeed", {speed = 32})
end)

jumpB.MouseButton1Click:Connect(function()
    send("setJump", {power = 100})
end)

tpB.MouseButton1Click:Connect(function()
    send("tpNamed", {name = "PontoA"})
end)

toolB.MouseButton1Click:Connect(function()
    send("giveTool", {toolName = "AdminSword"})
end)

godB.MouseButton1Click:Connect(function()
    send("godmode")
end)

killB.MouseButton1Click:Connect(function()
    send("killme")
end)

brightB.MouseButton1Click:Connect(function()
    send("toggleBright")
end)

-- Toggle/hotkey (RightControl)
local open = false
local function setVisible(v)
    open = v
    frame.Visible = v
    local goal = {Size = v and UDim2.fromOffset(320, 360) or UDim2.fromOffset(10, 10)}
    TweenService:Create(frame, TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), goal):Play()
end

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.RightControl then
        setVisible(not open)
    end
end)

-- Arrastar
local dragging, dragStart, startPos = false, nil, nil
frame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
    end
end)
frame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)
UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        frame.Position = UDim2.fromOffset(startPos.X.Offset + delta.X, startPos.Y.Offset + delta.Y)
    end
end)

print("[PAPAI GALO HUB][Client] Pressione RightCtrl para abrir/fechar.")
