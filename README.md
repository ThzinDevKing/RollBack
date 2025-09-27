lua
local code = [[
local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local StarterGui = game:GetService("StarterGui")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local rollbackData = {
    enabled = false,
    savedState = {},
    monitoring = false
}

local function saveCurrentState()
    rollbackData.savedState = {
        timestamp = tick(),
        stats = {},
        position = player.Character and player.Character.HumanoidRootPart.Position or Vector3.new(0, 0, 0)
    }
    
    local leaderstats = player:FindFirstChild("leaderstats")
    if leaderstats then
        for _, stat in pairs(leaderstats:GetChildren()) do
            if stat.ClassName == "IntValue" or stat.ClassName == "NumberValue" then
                rollbackData.savedState.stats[stat.Name] = stat.Value
            end
        end
    end
    
    rollbackData.enabled = true
    rollbackData.monitoring = true
    
    StarterGui:SetCore("SendNotification", {
        Title = "💾 ESTADO SALVO";
        Text = "Rollback pronto para uso!";
        Duration = 3;
    })
end

local function executeRollback()
    if not rollbackData.enabled then
        StarterGui:SetCore("SendNotification", {
            Title = "❌ ERRO";
            Text = "Salve um estado primeiro!";
            Duration = 3;
        })
        return
    end
    
    StarterGui:SetCore("SendNotification", {
        Title = "🔄 ROLLBACK ATIVO";
        Text = "Reiniciando jogo em 3 segundos...";
        Duration = 3;
    })
    
    wait(3)
    
    pcall(function()
        TeleportService:Teleport(game.PlaceId, player)
    end)
end

local function createGUI()
    if playerGui:FindFirstChild("RollbackGUI") then
        playerGui.RollbackGUI:Destroy()
    end
    
    local gui = Instance.new("ScreenGui")
    gui.Name = "RollbackGUI"
    gui.ResetOnSpawn = false
    gui.Parent = playerGui
    
    local frame = Instance.new("Frame")
    frame.Name = "MainFrame"
    frame.Size = UDim2.new(0, 200, 0, 120)
    frame.Position = UDim2.new(0, 20, 0.5, -60)
    frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    frame.BorderSizePixel = 0
    frame.Parent = gui
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = frame
    
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 25)
    title.Position = UDim2.new(0, 0, 0, 5)
    title.BackgroundTransparency = 1
    title.Text = "🔄 ROLLBACK"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextSize = 14
    title.Font = Enum.Font.GothamBold
    title.Parent = frame
    
    local saveBtn = Instance.new("TextButton")
    saveBtn.Size = UDim2.new(0.9, 0, 0, 30)
    saveBtn.Position = UDim2.new(0.05, 0, 0, 35)
    saveBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
    saveBtn.Text = "💾 SALVAR ESTADO"
    saveBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    saveBtn.TextSize = 12
    saveBtn.Font = Enum.Font.Gotham
    saveBtn.Parent = frame
    
    local saveCorner = Instance.new("UICorner")
    saveCorner.CornerRadius = UDim.new(0, 4)
    saveCorner.Parent = saveBtn
    
    local rollbackBtn = Instance.new("TextButton")
    rollbackBtn.Size = UDim2.new(0.9, 0, 0, 30)
    rollbackBtn.Position = UDim2.new(0.05, 0, 0, 75)
    rollbackBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    rollbackBtn.Text = "🔄 ROLLBACK"
    rollbackBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    rollbackBtn.TextSize = 12
    rollbackBtn.Font = Enum.Font.Gotham
    rollbackBtn.Parent = frame
    
    local rollbackCorner = Instance.new("UICorner")
    rollbackCorner.CornerRadius = UDim.new(0, 4)
    rollbackCorner.Parent = rollbackBtn
    
    saveBtn.MouseButton1Click:Connect(saveCurrentState)
    rollbackBtn.MouseButton1Click:Connect(executeRollback)
    
    local minimized = false
    title.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            minimized = not minimized
            if minimized then
                frame:TweenSize(UDim2.new(0, 200, 0, 30), "Out", "Quad", 0.3)
                saveBtn.Visible = false
                rollbackBtn.Visible = false
            else
                frame:TweenSize(UDim2.new(0, 200, 0, 120), "Out", "Quad", 0.3)
                saveBtn.Visible = true
                rollbackBtn.Visible = true
            end
        end
    end)
end

UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    
    if input.KeyCode == Enum.KeyCode.F1 then
        saveCurrentState()
    elseif input.KeyCode == Enum.KeyCode.F2 then
        executeRollback()
    end
end)

player.Chatted:Connect(function(msg)
    local command = msg:lower()
    if command == "/rollback" or command == "/rb" then
        executeRollback()
    elseif command == "/save" or command == "/sv" then
        saveCurrentState()
    elseif command == "/help" or command == "/ajuda" then
        StarterGui:SetCore("SendNotification", {
            Title = "📋 COMANDOS";
            Text = "F1=Salvar | F2=Rollback | /save | /rollback";
            Duration = 5;
        })
    end
end)

spawn(function()
    wait(1)
    createGUI()
    
    StarterGui:SetCore("SendNotification", {
        Title = "✅ ROLLBACK ATIVO";
        Text = "F1=Salvar | F2=Rollback | Clique no título para minimizar";
        Duration = 8;
    })
end)
]]

loadstring(code)()
