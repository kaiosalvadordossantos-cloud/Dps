Action: file_editor create /app/AdminPanel_System.lua --file-text "-- SISTEMA DE ADMINISTRAÇÃO \"ADIMIN\" 
-- Painel complexo e chamativo para Mini City RP
-- Criado com interface moderna e funcionalidades completas

local Players = game:GetService(\"Players\")
local TweenService = game:GetService(\"TweenService\")
local UserInputService = game:GetService(\"UserInputService\")
local RunService = game:GetService(\"RunService\")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild(\"PlayerGui\")

-- CONFIGURAÇÕES DO SISTEMA
local ADMIN_IDS = {
    [123456789] = true, -- Substitua pelo seu UserID
    [987654321] = true, -- Adicione mais IDs de administradores
}

-- LISTAS DE ITENS DISPONÍVEIS
local WEAPONS = {
    {name = \"Parafal\", id = \"weapon_parafal\", icon = \"🔫\"},
    {name = \"UZI\", id = \"weapon_uzi\", icon = \"🔫\"},
    {name = \"G3\", id = \"weapon_g3\", icon = \"🔫\"},
    {name = \"AR-15\", id = \"weapon_ar15\", icon = \"🔫\"},
    {name = \"C4\", id = \"weapon_c4\", icon = \"💣\"},
    {name = \"AK-47\", id = \"weapon_ak47\", icon = \"🔫\"},
    {name = \"M4A1\", id = \"weapon_m4a1\", icon = \"🔫\"},
    {name = \"Sniper\", id = \"weapon_sniper\", icon = \"🔫\"},
    {name = \"Pistol\", id = \"weapon_pistol\", icon = \"🔫\"},
    {name = \"Shotgun\", id = \"weapon_shotgun\", icon = \"🔫\"},
}

local VEHICLES = {
    {name = \"Puro Sangue\", id = \"car_purosangue\", icon = \"🏎️\"},
    {name = \"F1 Ferrari\", id = \"car_f1_ferrari\", icon = \"🏎️\"},
    {name = \"F1 Red Bull\", id = \"car_f1_redbull\", icon = \"🏎️\"},
    {name = \"Dodge Challenger\", id = \"car_dodge_challenger\", icon = \"🚗\"},
    {name = \"Supra MK4\", id = \"car_supra_mk4\", icon = \"🚗\"},
    {name = \"Maybach\", id = \"car_maybach\", icon = \"🚗\"},
    {name = \"La Ferrari\", id = \"car_laferrari\", icon = \"🏎️\"},
    {name = \"Ferrari 418\", id = \"car_ferrari_418\", icon = \"🏎️\"},
    {name = \"Lamborghini\", id = \"car_lamborghini\", icon = \"🏎️\"},
    {name = \"Bugatti\", id = \"car_bugatti\", icon = \"🏎️\"},
    {name = \"McLaren\", id = \"car_mclaren\", icon = \"🏎️\"},
    {name = \"BMW M3\", id = \"car_bmw_m3\", icon = \"🚗\"},
}

-- VERIFICAÇÃO DE PERMISSÃO
local function isAdmin()
    return ADMIN_IDS[player.UserId] or false
end

if not isAdmin() then
    warn(\"Acesso negado: Você não tem permissão de administrador\")
    return
end

-- CRIAÇÃO DA INTERFACE PRINCIPAL
local function createMainGUI()
    -- Remover GUI existente se houver
    local existingGUI = playerGui:FindFirstChild(\"AdiminPanel\")
    if existingGUI then
        existingGUI:Destroy()
    end
    
    -- GUI Principal
    local screenGui = Instance.new(\"ScreenGui\")
    screenGui.Name = \"AdiminPanel\"
    screenGui.ResetOnSpawn = false
    screenGui.Parent = playerGui
    
    -- Frame Principal
    local mainFrame = Instance.new(\"Frame\")
    mainFrame.Name = \"MainFrame\"
    mainFrame.Size = UDim2.new(0, 800, 0, 600)
    mainFrame.Position = UDim2.new(0.5, -400, 0.5, -300)
    mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
    mainFrame.BorderSizePixel = 0
    mainFrame.Parent = screenGui
    
    -- Efeito de sombra
    local shadow = Instance.new(\"ImageLabel\")
    shadow.Name = \"Shadow\"
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.BackgroundTransparency = 1
    shadow.Image = \"rbxasset://textures/ui/Controls/DropShadow.png\"
    shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
    shadow.ImageTransparency = 0.5
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(10, 10, 118, 118)
    shadow.Parent = mainFrame
    
    -- Borda com gradiente
    local gradient = Instance.new(\"UIGradient\")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 100, 100)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(100, 100, 255)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(100, 255, 100))
    })
    gradient.Parent = mainFrame
    
    -- Corner arredondado
    local corner = Instance.new(\"UICorner\")
    corner.CornerRadius = UDim.new(0, 15)
    corner.Parent = mainFrame
    
    -- Header do painel
    local header = Instance.new(\"Frame\")
    header.Name = \"Header\"
    header.Size = UDim2.new(1, 0, 0, 60)
    header.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
    header.BorderSizePixel = 0
    header.Parent = mainFrame
    
    local headerCorner = Instance.new(\"UICorner\")
    headerCorner.CornerRadius = UDim.new(0, 15)
    headerCorner.Parent = header
    
    -- Título do painel
    local title = Instance.new(\"TextLabel\")
    title.Name = \"Title\"
    title.Size = UDim2.new(0.7, 0, 1, 0)
    title.Position = UDim2.new(0, 20, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = \"🛡️ PAINEL ADIMIN 🛡️\"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextScaled = true
    title.Font = Enum.Font.GothamBold
    title.Parent = header
    
    -- Botão de fechar
    local closeButton = Instance.new(\"TextButton\")
    closeButton.Name = \"CloseButton\"
    closeButton.Size = UDim2.new(0, 40, 0, 40)
    closeButton.Position = UDim2.new(1, -50, 0, 10)
    closeButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    closeButton.Text = \"✕\"
    closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeButton.TextSize = 20
    closeButton.Font = Enum.Font.GothamBold
    closeButton.Parent = header
    
    local closeCorner = Instance.new(\"UICorner\")
    closeCorner.CornerRadius = UDim.new(0, 8)
    closeCorner.Parent = closeButton
    
    return screenGui, mainFrame, header
end

-- CRIAÇÃO DAS ABAS
local function createTabs(mainFrame)
    local tabFrame = Instance.new(\"Frame\")
    tabFrame.Name = \"TabFrame\"
    tabFrame.Size = UDim2.new(1, -20, 0, 50)
    tabFrame.Position = UDim2.new(0, 10, 0, 70)
    tabFrame.BackgroundTransparency = 1
    tabFrame.Parent = mainFrame
    
    -- Aba Veículos
    local vehicleTab = Instance.new(\"TextButton\")
    vehicleTab.Name = \"VehicleTab\"
    vehicleTab.Size = UDim2.new(0.5, -5, 1, 0)
    vehicleTab.Position = UDim2.new(0, 0, 0, 0)
    vehicleTab.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
    vehicleTab.Text = \"🚗 VEÍCULOS\"
    vehicleTab.TextColor3 = Color3.fromRGB(255, 255, 255)
    vehicleTab.TextSize = 16
    vehicleTab.Font = Enum.Font.GothamBold
    vehicleTab.Parent = tabFrame
    
    local vehicleCorner = Instance.new(\"UICorner\")
    vehicleCorner.CornerRadius = UDim.new(0, 10)
    vehicleCorner.Parent = vehicleTab
    
    -- Aba Armas
    local weaponTab = Instance.new(\"TextButton\")
    weaponTab.Name = \"WeaponTab\"
    weaponTab.Size = UDim2.new(0.5, -5, 1, 0)
    weaponTab.Position = UDim2.new(0.5, 5, 0, 0)
    weaponTab.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
    weaponTab.Text = \"🔫 ARMAS\"
    weaponTab.TextColor3 = Color3.fromRGB(255, 255, 255)
    weaponTab.TextSize = 16
    weaponTab.Font = Enum.Font.GothamBold
    weaponTab.Parent = tabFrame
    
    local weaponCorner = Instance.new(\"UICorner\")
    weaponCorner.CornerRadius = UDim.new(0, 10)
    weaponCorner.Parent = weaponTab
    
    return vehicleTab, weaponTab
end

-- CRIAÇÃO DO CONTEÚDO SCROLLABLE
local function createScrollableContent(mainFrame, items, itemType)
    local contentFrame = Instance.new(\"Frame\")
    contentFrame.Name = itemType .. \"Content\"
    contentFrame.Size = UDim2.new(1, -20, 1, -150)
    contentFrame.Position = UDim2.new(0, 10, 0, 130)
    contentFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    contentFrame.BorderSizePixel = 0
    contentFrame.Parent = mainFrame
    
    local contentCorner = Instance.new(\"UICorner\")
    contentCorner.CornerRadius = UDim.new(0, 10)
    contentCorner.Parent = contentFrame
    
    -- ScrollingFrame
    local scrollFrame = Instance.new(\"ScrollingFrame\")
    scrollFrame.Name = \"ScrollFrame\"
    scrollFrame.Size = UDim2.new(1, -10, 1, -10)
    scrollFrame.Position = UDim2.new(0, 5, 0, 5)
    scrollFrame.BackgroundTransparency = 1
    scrollFrame.ScrollBarThickness = 8
    scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 255)
    scrollFrame.Parent = contentFrame
    
    -- Grid Layout
    local gridLayout = Instance.new(\"UIGridLayout\")
    gridLayout.CellSize = UDim2.new(0, 180, 0, 80)
    gridLayout.CellPadding = UDim2.new(0, 10, 0, 10)
    gridLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
    gridLayout.VerticalAlignment = Enum.VerticalAlignment.Top
    gridLayout.Parent = scrollFrame
    
    -- Criar botões para cada item
    for i, item in ipairs(items) do
        local itemButton = Instance.new(\"TextButton\")
        itemButton.Name = item.id
        itemButton.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        itemButton.Text = item.icon .. \"\n\" .. item.name
        itemButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        itemButton.TextSize = 14
        itemButton.Font = Enum.Font.Gotham
        itemButton.Parent = scrollFrame
        
        local itemCorner = Instance.new(\"UICorner\")
        itemCorner.CornerRadius = UDim.new(0, 8)
        itemCorner.Parent = itemButton
        
        -- Efeito hover
        local function onHover()
            local tween = TweenService:Create(itemButton, 
                TweenInfo.new(0.2, Enum.EasingStyle.Quad), 
                {BackgroundColor3 = Color3.fromRGB(80, 80, 120)}
            )
            tween:Play()
        end
        
        local function onLeave()
            local tween = TweenService:Create(itemButton, 
                TweenInfo.new(0.2, Enum.EasingStyle.Quad), 
                {BackgroundColor3 = Color3.fromRGB(60, 60, 80)}
            )
            tween:Play()
        end
        
        itemButton.MouseEnter:Connect(onHover)
        itemButton.MouseLeave:Connect(onLeave)
        
        -- Ação do botão
        itemButton.MouseButton1Click:Connect(function()
            spawnItem(item, itemType)
        end)
    end
    
    -- Atualizar tamanho do canvas
    local contentSize = gridLayout.AbsoluteContentSize
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, contentSize.Y + 20)
    
    return contentFrame
end

-- FUNÇÃO PARA SPAWNAR ITENS
function spawnItem(item, itemType)
    local success = false
    
    if itemType == \"Vehicle\" then
        -- Lógica para spawnar veículos
        print(\"🚗 Spawnando veículo:\", item.name)
        -- Aqui você adiciona a lógica específica do seu jogo para spawnar veículos
        success = true
    elseif itemType == \"Weapon\" then
        -- Lógica para spawnar armas
        print(\"🔫 Spawnando arma:\", item.name)
        -- Aqui você adiciona a lógica específica do seu jogo para spawnar armas
        success = true
    end
    
    -- Feedback visual
    if success then
        local message = Instance.new(\"Message\")
        message.Text = \"✅ \" .. item.name .. \" spawnado com sucesso!\"
        message.Parent = game.Workspace
        game:GetService(\"Debris\"):AddItem(message, 3)
    end
end

-- SISTEMA DE NOTIFICAÇÕES
local function createNotification(text, color)
    local notification = Instance.new(\"Frame\")
    notification.Size = UDim2.new(0, 300, 0, 60)
    notification.Position = UDim2.new(1, -320, 0, 20)
    notification.BackgroundColor3 = color or Color3.fromRGB(50, 50, 50)
    notification.Parent = playerGui
    
    local corner = Instance.new(\"UICorner\")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = notification
    
    local label = Instance.new(\"TextLabel\")
    label.Size = UDim2.new(1, -20, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextSize = 14
    label.Font = Enum.Font.Gotham
    label.TextWrapped = true
    label.Parent = notification
    
    -- Animação de entrada
    local tween = TweenService:Create(notification,
        TweenInfo.new(0.5, Enum.EasingStyle.Back),
        {Position = UDim2.new(1, -320, 0, 20)}
    )
    tween:Play()
    
    -- Auto destruir
    game:GetService(\"Debris\"):AddItem(notification, 4)
end

-- INICIALIZAÇÃO DO PAINEL
local function initializePanel()
    local gui, mainFrame, header = createMainGUI()
    local vehicleTab, weaponTab = createTabs(mainFrame)
    
    local vehicleContent = createScrollableContent(mainFrame, VEHICLES, \"Vehicle\")
    local weaponContent = createScrollableContent(mainFrame, WEAPONS, \"Weapon\")
    
    -- Estado inicial
    vehicleContent.Visible = true
    weaponContent.Visible = false
    vehicleTab.BackgroundColor3 = Color3.fromRGB(70, 170, 70)
    
    -- Sistema de abas
    vehicleTab.MouseButton1Click:Connect(function()
        vehicleContent.Visible = true
        weaponContent.Visible = false
        vehicleTab.BackgroundColor3 = Color3.fromRGB(70, 170, 70)
        weaponTab.BackgroundColor3 = Color3.fromRGB(150, 50, 50)
    end)
    
    weaponTab.MouseButton1Click:Connect(function()
        vehicleContent.Visible = false
        weaponContent.Visible = true
        weaponTab.BackgroundColor3 = Color3.fromRGB(170, 70, 70)
        vehicleTab.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
    end)
    
    -- Botão fechar
    local closeButton = header:FindFirstChild(\"CloseButton\")
    if closeButton then
        closeButton.MouseButton1Click:Connect(function()
            gui:Destroy()
        end)
    end
    
    -- Tornar o painel arrastável
    local dragging = false
    local dragStart = nil
    local startPos = nil
    
    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragStart = input.Position
            startPos = mainFrame.Position
        end
    end)
    
    header.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local delta = input.Position - dragStart
            mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, 
                                         startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    
    -- Notificação de inicialização
    createNotification(\"🛡️ Painel Adimin carregado com sucesso!\", Color3.fromRGB(50, 150, 50))
end

-- COMANDO PARA ABRIR O PAINEL
local function onChatted(message)
    local command = message:lower()
    if command == \"/adimin\" or command == \"/admin\" then
        initializePanel()
    end
end

-- CONECTAR EVENTOS
player.Chatted:Connect(onChatted)

-- TECLA DE ATALHO (INSERT)
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.Insert then
        initializePanel()
    end
end)

print(\"🛡️ Sistema Adimin carregado! Use /adimin ou pressione INSERT para abrir o painel\")"
Observation: Create successful: /app/AdminPanel_System.lua
