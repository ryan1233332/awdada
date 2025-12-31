local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local savedCFrame = nil -- Variável que guardará a posição salva

-- Configurações de Teclas
local KEY_SAVE = Enum.KeyCode.P -- P para Salvar
local KEY_TP = Enum.KeyCode.T   -- T para Teleportar

-- Função para Salvar a Posição
local function savePosition()
    local character = player.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        savedCFrame = character.HumanoidRootPart.CFrame
        print("📍 Posição salva com sucesso!")
    end
end

-- Função para Teleportar
local function teleportToSaved()
    local character = player.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        if savedCFrame then
            character.HumanoidRootPart.CFrame = savedCFrame
            print("⚡ Teleportado!")
        else
            warn("❌ Nenhuma posição salva encontrada. Aperte 'P' primeiro.")
        end
    end
end

-- Detectar as teclas pressionadas
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end -- Ignora se você estiver digitando no chat

    if input.KeyCode == KEY_SAVE then
        savePosition()
    elseif input.KeyCode == KEY_TP then
        teleportToSaved()
    end
end)
