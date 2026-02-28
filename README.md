local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local highlightAtivo = false
local highlight

local function criarHighlight(character)
    highlight = Instance.new("Highlight")
    highlight.FillColor = Color3.fromRGB(170, 0, 255) -- Roxo
    highlight.OutlineColor = Color3.fromRGB(120, 0, 200)
    highlight.FillTransparency = 0.3
    highlight.OutlineTransparency = 0
    highlight.Parent = character
end

local function removerHighlight()
    if highlight then
        highlight:Destroy()
        highlight = nil
    end
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.L then
        local character = player.Character
        if not character then return end
        
        highlightAtivo = not highlightAtivo
        
        if highlightAtivo then
            criarHighlight(character)
        else
            removerHighlight()
        end
    end
end)
