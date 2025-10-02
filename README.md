-- LocalScript: Tips 1.0 Hub
-- Coloca este script en StarterGui (StarterPlayer > StarterPlayerScripts también sirve)

-- Crear ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "TipsHub"
ScreenGui.ResetOnSpawn = false -- para que no desaparezca al respawnear
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Crear Frame principal
local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 220, 0, 260)
Frame.Position = UDim2.new(0.05, 0, 0.2, 0)
Frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
Frame.Active = true
Frame.Draggable = true
Frame.Parent = ScreenGui

-- Título
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
Title.Text = "Tips 1.0"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 22
Title.Parent = Frame

-- Función para crear botones
local function createButton(text, yPos, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -20, 0, 40)
    Button.Position = UDim2.new(0, 10, 0, yPos)
    Button.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
    Button.Text = text
    Button.TextColor3 = Color3.fromRGB(255, 255, 255)
    Button.Font = Enum.Font.SourceSansBold
    Button.TextSize = 18
    Button.Parent = Frame

    Button.MouseButton1Click:Connect(callback)
end

-- Botón TLT (Traspasar paredes)
createButton("TLT - Traspasar paredes", 50, function()
    local player = game.Players.LocalPlayer
    local char = player.Character or player.CharacterAdded:Wait()
    for _, part in pairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end
end)

-- Botón SPW (Spawnear índice)
createButton("SPW - Spawnear índice", 100, function()
    local player = game.Players.LocalPlayer
    local char = player.Character or player.CharacterAdded:Wait()
    local rs = game:GetService("ReplicatedStorage")
    for _, obj in pairs(rs:GetChildren()) do
        if obj:IsA("Model") or obj:IsA("Part") then
            local clone = obj:Clone()
            clone.Parent = workspace
            if clone:IsA("Model") and clone:FindFirstChild("PrimaryPart") then
                clone:SetPrimaryPartCFrame(char.HumanoidRootPart.CFrame * CFrame.new(0, 5, 0))
            elseif clone:IsA("Part") then
                clone.Position = char.HumanoidRootPart.Position + Vector3.new(0, 5, 0)
            end
        end
    end
end)

-- Botón INV (Invisibilidad)
createButton("INV - Invisibilidad", 150, function()
    local player = game.Players.LocalPlayer
    local char = player.Character or player.CharacterAdded:Wait()
    for _, part in pairs(char:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            part.Transparency = 1
        end
    end
end)
