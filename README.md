

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

-- Módulo principal
local BrainrotDashboard = {}
BrainrotDashboard.__index = BrainrotDashboard

-- Configurações
local CONFIG = {
    UI_POSITION = UDim2.new(0.02, 0, 0.02, 0),
    UI_SIZE = UDim2.new(0.25, 0, 0.4, 0),
    THEME = {
        PRIMARY = Color3.fromRGB(103, 58, 183),
        SECONDARY = Color3.fromRGB(76, 175, 80),
        DANGER = Color3.fromRGB(244, 67, 54),
        WARNING = Color3.fromRGB(255, 193, 7),
        DARK = Color3.fromRGB(33, 33, 33),
        LIGHT = Color3.fromRGB(245, 245, 245),
        SUCCESS = Color3.fromRGB(76, 175, 80)
    },
    ANIMATION_SPEED = 0.3,
    INVISIBILITY_COOLDOWN = 30,
    INVISIBILITY_DURATION = 10
}

-- Dados simulados do Brainrot
local BRAINROT_DATA = {
    COMMON = {
        Color = Color3.fromRGB(158, 158, 158),
        Icon = "rbxassetid://10734947620",
        Glow = false
    },
    RARE = {
        Color = Color3.fromRGB(33, 150, 243),
        Icon = "rbxassetid://10734948872",
        Glow = true
    },
    EPIC = {
        Color = Color3.fromRGB(156, 39, 176),
        Icon = "rbxassetid://10734949660",
        Glow = true
    },
    LEGENDARY = {
        Color = Color3.fromRGB(255, 193, 7),
        Icon = "rbxassetid://10734950420",
        Glow = true
    }
}

function BrainrotDashboard.new()
    local self = setmetatable({}, BrainrotDashboard)
    
    self.player = Players.LocalPlayer
    self.gui = nil
    self.isVisible = false
    self.isInvisible = false
    self.invisibilityCooldown = 0
    self.cooldownEndTime = 0
    
    self:Initialize()
    return self
end

function BrainrotDashboard:Initialize()
    self:CreateUI()
    self:SetupConnections()
    self:LoadPlayerData()
    
    -- Inicializar tema
    self:SetTheme("dark")
end

function BrainrotDashboard:CreateUI()
    -- Criar ScreenGui
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "BrainrotDashboard"
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.ResetOnSpawn = false
    screenGui.Parent = self.player:WaitForChild("PlayerGui")
    
    -- Container principal
    local mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainFrame"
    mainFrame.Size = CONFIG.UI_SIZE
    mainFrame.Position = CONFIG.UI_POSITION
    mainFrame.BackgroundColor3 = CONFIG.THEME.DARK
    mainFrame.BackgroundTransparency = 0.05
    mainFrame.BorderSizePixel = 0
    mainFrame.ClipsDescendants = true
    
    -- Cantos arredondados
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = mainFrame
    
    -- Sombra
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.Size = UDim2.new(1, 20, 1, 20)
    shadow.Position = UDim2.new(0, -10, 0, -10)
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://1316045217"
    shadow.ImageColor3 = Color3.new(0, 0, 0)
    shadow.ImageTransparency = 0.8
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(10, 10, 118, 118)
    shadow.Parent = mainFrame
    
    -- Header
    local header = Instance.new("Frame")
    header.Name = "Header"
    header.Size = UDim2.new(1, 0, 0, 60)
    header.BackgroundColor3 = CONFIG.THEME.PRIMARY
    header.BackgroundTransparency = 0.1
    header.BorderSizePixel = 0
    header.Parent = mainFrame
    
    local headerCorner = Instance.new("UICorner")
    headerCorner.CornerRadius = UDim.new(0, 12)
    headerCorner.Parent = header
    
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, -20, 1, 0)
    title.Position = UDim2.new(0, 10, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "🧠 BRAINROT DASHBOARD"
    title.TextColor3 = Color3.new(1, 1, 1)
    title.TextSize = 18
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = header
    
    -- Toggle button
    local toggleButton = Instance.new("TextButton")
    toggleButton.Name = "ToggleButton"
    toggleButton.Size = UDim2.new(0, 30, 0, 30)
    toggleButton.Position = UDim2.new(1, -40, 0.5, -15)
    toggleButton.BackgroundColor3 = Color3.new(1, 1, 1)
    toggleButton.BackgroundTransparency = 0.9
    toggleButton.Text = "−"
    toggleButton.TextColor3 = Color3.new(1, 1, 1)
    toggleButton.TextSize = 20
    toggleButton.Font = Enum.Font.GothamBold
    toggleButton.Parent = header
    
    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(0, 8)
    toggleCorner.Parent = toggleButton
    
    -- Content area
    local content = Instance.new("Frame")
    content.Name = "Content"
    content.Size = UDim2.new(1, 0, 1, -60)
    content.Position = UDim2.new(0, 0, 0, 60)
    content.BackgroundTransparency = 1
    content.Parent = mainFrame
    
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 10)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = content
    
    -- Player info section
    local playerSection = self:CreatePlayerSection()
    playerSection.Parent = content
    
    -- Brainrot info section
    local brainrotSection = self:CreateBrainrotSection()
    brainrotSection.Parent = content
    
    -- Invisibility section
    local invisibilitySection = self:CreateInvisibilitySection()
    invisibilitySection.Parent = content
    
    -- Teleport section
    local teleportSection = self:CreateTeleportSection()
    teleportSection.Parent = content
    
    -- Theme toggle
    local themeSection = self:CreateThemeSection()
    themeSection.Parent = content
    
    self.gui = screenGui
    self.mainFrame = mainFrame
    self.content = content
    self.toggleButton = toggleButton
    
    -- Animar entrada
    self:AnimateEntrance()
end

function BrainrotDashboard:CreatePlayerSection()
    local section = Instance.new("Frame")
    section.Name = "PlayerSection"
    section.Size = UDim2.new(1, -20, 0, 80)
    section.Position = UDim2.new(0, 10, 0, 0)
    section.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    section.BackgroundTransparency = 0.1
    section.BorderSizePixel = 0
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = section
    
    -- Player avatar
    local avatar = Instance.new("ImageLabel")
    avatar.Name = "Avatar"
    avatar.Size = UDim2.new(0, 60, 0, 60)
    avatar.Position = UDim2.new(0, 10, 0.5, -30)
    avatar.BackgroundColor3 = CONFIG.THEME.PRIMARY
    avatar.BorderSizePixel = 0
    
    local avatarCorner = Instance.new("UICorner")
    avatarCorner.CornerRadius = UDim.new(0, 8)
    avatarCorner.Parent = avatar
    
    local avatarIcon = Instance.new("ImageLabel")
    avatarIcon.Size = UDim2.new(0.6, 0, 0.6, 0)
    avatarIcon.Position = UDim2.new(0.2, 0, 0.2, 0)
    avatarIcon.BackgroundTransparency = 1
    avatarIcon.Image = "rbxassetid://10734940336"
    avatarIcon.Parent = avatar
    
    -- Player info
    local playerName = Instance.new("TextLabel")
    playerName.Name = "PlayerName"
    playerName.Size = UDim2.new(0.6, 0, 0, 25)
    playerName.Position = UDim2.new(0, 80, 0, 15)
    playerName.BackgroundTransparency = 1
    playerName.Text = "Carregando..."
    playerName.TextColor3 = Color3.new(1, 1, 1)
    playerName.TextSize = 16
    playerName.Font = Enum.Font.GothamBold
    playerName.TextXAlignment = Enum.TextXAlignment.Left
    playerName.Parent = section
    
    local playerId = Instance.new("TextLabel")
    playerId.Name = "PlayerId"
    playerId.Size = UDim2.new(0.6, 0, 0, 20)
    playerId.Position = UDim2.new(0, 80, 0, 40)
    playerId.BackgroundTransparency = 1
    playerId.Text = "ID: --"
    playerId.TextColor3 = Color3.fromRGB(200, 200, 200)
    playerId.TextSize = 14
    playerId.Font = Enum.Font.Gotham
    playerId.TextXAlignment = Enum.TextXAlignment.Left
    playerId.Parent = section
    
    avatar.Parent = section
    
    return section
end

function BrainrotDashboard:CreateBrainrotSection()
    local section = Instance.new("Frame")
    section.Name = "BrainrotSection"
    section.Size = UDim2.new(1, -20, 0, 120)
    section.Position = UDim2.new(0, 10, 0, 0)
    section.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    section.BackgroundTransparency = 0.1
    section.BorderSizePixel = 0
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = section
    
    -- Title
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, -20, 0, 25)
    title.Position = UDim2.new(0, 10, 0, 10)
    title.BackgroundTransparency = 1
    title.Text = "🧠 MELHOR BRAINROT"
    title.TextColor3 = Color3.new(1, 1, 1)
    title.TextSize = 14
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = section
    
    -- Brainrot display
    local display = Instance.new("Frame")
    display.Name = "BrainrotDisplay"
    display.Size = UDim2.new(1, -20, 0, 70)
    display.Position = UDim2.new(0, 10, 0, 40)
    display.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    display.BorderSizePixel = 0
    
    local displayCorner = Instance.new("UICorner")
    displayCorner.CornerRadius = UDim.new(0, 6)
    displayCorner.Parent = display
    
    -- Ícone do brainrot
    local icon = Instance.new("ImageLabel")
    icon.Name = "Icon"
    icon.Size = UDim2.new(0, 50, 0, 50)
    icon.Position = UDim2.new(0, 10, 0.5, -25)
    icon.BackgroundTransparency = 1
    icon.Image = BRAINROT_DATA.COMMON.Icon
    icon.Parent = display
    
    -- Info
    local brainrotName = Instance.new("TextLabel")
    brainrotName.Name = "BrainrotName"
    brainrotName.Size = UDim2.new(0.6, 0, 0, 25)
    brainrotName.Position = UDim2.new(0, 70, 0, 10)
    brainrotName.BackgroundTransparency = 1
    brainrotName.Text = "Carregando..."
    brainrotName.TextColor3 = Color3.new(1, 1, 1)
    brainrotName.TextSize = 16
    brainrotName.Font = Enum.Font.GothamBold
    brainrotName.TextXAlignment = Enum.TextXAlignment.Left
    brainrotName.Parent = display
    
    local brainrotRarity = Instance.new("TextLabel")
    brainrotRarity.Name = "BrainrotRarity"
    brainrotRarity.Size = UDim2.new(0.6, 0, 0, 20)
    brainrotRarity.Position = UDim2.new(0, 70, 0, 35)
    brainrotRarity.BackgroundTransparency = 1
    brainrotRarity.Text = "Raridade: --"
    brainrotRarity.TextColor3 = BRAINROT_DATA.COMMON.Color
    brainrotRarity.TextSize = 14
    brainrotRarity.Font = Enum.Font.Gotham
    brainrotRarity.TextXAlignment = Enum.TextXAlignment.Left
    brainrotRarity.Parent = display
    
    -- Score/Value
    local scoreFrame = Instance.new("Frame")
    scoreFrame.Name = "ScoreFrame"
    scoreFrame.Size = UDim2.new(0, 60, 0, 25)
    scoreFrame.Position = UDim2.new(1, -70, 0.5, -12.5)
    scoreFrame.BackgroundColor3 = CONFIG.THEME.PRIMARY
    scoreFrame.BorderSizePixel = 0
    
    local scoreCorner = Instance.new("UICorner")
    scoreCorner.CornerRadius = UDim.new(0, 6)
    scoreCorner.Parent = scoreFrame
    
    local scoreText = Instance.new("TextLabel")
    scoreText.Name = "Score"
    scoreText.Size = UDim2.new(1, 0, 1, 0)
    scoreText.BackgroundTransparency = 1
    scoreText.Text = "0"
    scoreText.TextColor3 = Color3.new(1, 1, 1)
    scoreText.TextSize = 16
    scoreText.Font = Enum.Font.GothamBold
    scoreText.Parent = scoreFrame
    
    scoreFrame.Parent = display
    display.Parent = section
    
    return section
end

function BrainrotDashboard:CreateInvisibilitySection()
    local section = Instance.new("Frame")
    section.Name = "InvisibilitySection"
    section.Size = UDim2.new(1, -20, 0, 100)
    section.Position = UDim2.new(0, 10, 0, 0)
    section.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    section.BackgroundTransparency = 0.1
    section.BorderSizePixel = 0
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = section
    
    -- Title
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, -20, 0, 25)
    title.Position = UDim2.new(0, 10, 0, 10)
    title.BackgroundTransparency = 1
    title.Text = "👻 INVISIBILIDADE"
    title.TextColor3 = Color3.new(1, 1, 1)
    title.TextSize = 14
    title.Font = Enum.Font.GothamBold
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = section
    
    -- Status indicator
    local statusFrame = Instance.new("Frame")
    statusFrame.Name = "StatusFrame"
    statusFrame.Size = UDim2.new(0, 100, 0, 30)
    statusFrame.Position = UDim2.new(0, 10, 0, 40)
    statusFrame.BackgroundColor3 = CONFIG.THEME.DANGER
    statusFrame.BorderSizePixel = 0
    
    local statusCorner = Instance.new("UICorner")
    statusCorner.CornerRadius = UDim.new(0, 6)
    statusCorner.Parent = statusFrame
    
    local statusText = Instance.new("TextLabel")
    statusText.Name = "StatusText"
    statusText.Size = UDim2.new(1, 0, 1, 0)
    statusText.BackgroundTransparency = 1
    statusText.Text = "OFF"
    statusText.TextColor3 = Color3.new(1, 1, 1)
    statusText.TextSize = 14
    statusText.Font = Enum.Font.GothamBold
    statusText.Parent = statusFrame
    
    -- Activate button
    local activateButton = Instance.new("TextButton")
    activateButton.Name = "ActivateButton"
    activateButton.Size = UDim2.new(0, 120, 0, 30)
    activateButton.Position = UDim2.new(1, -130, 0, 40)
    activateButton.BackgroundColor3 = CONFIG.THEME.PRIMARY
    activateButton.Text = "ATIVAR"
    activateButton.TextColor3 = Color3.new(1, 1, 1)
    activateButton.TextSize = 14
    activateButton.Font = Enum.Font.GothamBold
    activateButton.AutoButtonColor = false
    
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 6)
    buttonCorner.Parent = activateButton
    
    -- Cooldown indicator
    local cooldownFrame = Instance.new("Frame")
    cooldownFrame.Name = "CooldownFrame"
    cooldownFrame.Size = UDim2.new(1, -20, 0, 4)
    cooldownFrame.Position = UDim2.new(0, 10, 1, -14)
    cooldownFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    cooldownFrame.BorderSizePixel = 0
    
    local cooldownCorner = Instance.new("UICorner")
    cooldownCorner.CornerRadius = UDim.new(1, 0)
    cooldownCorner.Parent = cooldownFrame
    
    local cooldownFill = Instance.new("Frame")
    cooldownFill.Name = "CooldownFill"
    cooldownFill.Size = UDim2.new(0, 0, 1, 0)
    cooldownFill.BackgroundColor3 = CONFIG.THEME.SUCCESS
    cooldownFill.BorderSizePixel = 0
    
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent = cooldownFill
    
    cooldownFill.Parent = cooldownFrame
    
    statusFrame.Parent = section
    activateButton.Parent = section
    cooldownFrame.Parent = section
    
    self.invisibilityButton = activateButton
    self.statusIndicator = statusFrame
    self.statusText = statusText
    self.cooldownFill = cooldownFill
    
    return section
end

function BrainrotDashboard:CreateTeleportSection()
    local section = Instance.new("Frame")
    section.Name = "TeleportSection"
    section.Size = UDim2.new(1, -20, 0, 60)
    section.Position = UDim2.new(0, 10, 0, 0)
    section.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    section.BackgroundTransparency = 0.1
    section.BorderSizePixel = 0
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = section
    
    -- Teleport button
    local teleportButton = Instance.new("TextButton")
    teleportButton.Name = "TeleportButton"
    teleportButton.Size = UDim2.new(1, -20, 0, 40)
    teleportButton.Position = UDim2.new(0, 10, 0, 10)
    teleportButton.BackgroundColor3 = CONFIG.THEME.SECONDARY
    teleportButton.Text = "🚀 TELEPORTAR PARA SERVIDOR"
    teleportButton.TextColor3 = Color3.new(1, 1, 1)
    teleportButton.TextSize = 14
    teleportButton.Font = Enum.Font.GothamBold
    teleportButton.AutoButtonColor = false
    
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 6)
    buttonCorner.Parent = teleportButton
    
    local loading = Instance.new("ImageLabel")
    loading.Name = "Loading"
    loading.Size = UDim2.new(0, 20, 0, 20)
    loading.Position = UDim2.new(1, -30, 0.5, -10)
    loading.BackgroundTransparency = 1
    loading.Image = "rbxassetid://10734943052"
    loading.ImageColor3 = Color3.new(1, 1, 1)
    loading.ImageTransparency = 1
    loading.Visible = false
    loading.Parent = teleportButton
    
    teleportButton.Parent = section
    
    self.teleportButton = teleportButton
    self.teleportLoading = loading
    
    return section
end

function BrainrotDashboard:CreateThemeSection()
    local section = Instance.new("Frame")
    section.Name = "ThemeSection"
    section.Size = UDim2.new(1, -20, 0, 40)
    section.Position = UDim2.new(0, 10, 0, 0)
    section.BackgroundTransparency = 1
    section.BorderSizePixel = 0
    
    -- Theme toggle
    local themeButton = Instance.new("TextButton")
    themeButton.Name = "ThemeButton"
    themeButton.Size = UDim2.new(0, 120, 0, 30)
    themeButton.Position = UDim2.new(1, -130, 0, 5)
    themeButton.BackgroundColor3 = CONFIG.THEME.PRIMARY
    themeButton.Text = "🌙 TEMA ESCURO"
    themeButton.TextColor3 = Color3.new(1, 1, 1)
    themeButton.TextSize = 12
    themeButton.Font = Enum.Font.Gotham
    themeButton.AutoButtonColor = false
    
    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 6)
    buttonCorner.Parent = themeButton
    
    themeButton.Parent = section
    
    self.themeButton = themeButton
    
    return section
end

function BrainrotDashboard:SetupConnections()
    -- Toggle UI
    self.toggleButton.MouseButton1Click:Connect(function()
        self:ToggleUI()
    end)
    
    -- Invisibility activation
    self.invisibilityButton.MouseButton1Click:Connect(function()
        self:ToggleInvisibility()
    end)
    
    -- Teleport button
    self.teleportButton.MouseButton1Click:Connect(function()
        self:TeleportToServer()
    end)
    
    -- Theme toggle
    self.themeButton.MouseButton1Click:Connect(function()
        self:ToggleTheme()
    end)
    
    -- Hover effects
    self:SetupHoverEffects()
end

function BrainrotDashboard:LoadPlayerData()
    -- Carregar dados do jogador
    local playerName = self.player.Name
    local playerId = tostring(self.player.UserId)
    
    -- Atualizar UI
    local playerSection = self.mainFrame:WaitForChild("Content"):WaitForChild("PlayerSection")
    playerSection:WaitForChild("PlayerName").Text = playerName
    playerSection:WaitForChild("PlayerId").Text = "ID: " .. playerId
    
    -- Simular dados do brainrot (em um jogo real, isso viria de DataStores)
    self:SimulateBrainrotData()
end

function BrainrotDashboard:SimulateBrainrotData()
    -- Gerar brainrot aleatório para demonstração
    local rarities = {"COMMON", "RARE", "EPIC", "LEGENDARY"}
    local selectedRarity = rarities[math.random(1, #rarities)]
    local brainrotData = BRAINROT_DATA[selectedRarity]
    
    -- Nomes baseados na raridade
    local names = {
        COMMON = "Brainrot Básico",
        RARE = "Brainrot Raro",
        EPIC = "Brainrot Épico",
        LEGENDARY = "Brainrot Lendário"
    }
    
    -- Gerar pontuação aleatória baseada na raridade
    local score = math.random(100, 1000)
    if selectedRarity == "RARE" then
        score = math.random(1000, 5000)
    elseif selectedRarity == "EPIC" then
        score = math.random(5000, 15000)
    elseif selectedRarity == "LEGENDARY" then
        score = math.random(15000, 50000)
    end
    
    -- Atualizar UI
    local brainrotSection = self.mainFrame:WaitForChild("Content"):WaitForChild("BrainrotSection")
    local display = brainrotSection:WaitForChild("BrainrotDisplay")
    
    display:WaitForChild("BrainrotName").Text = names[selectedRarity]
    display:WaitForChild("BrainrotRarity").Text = "Raridade: " .. selectedRarity
    display:WaitForChild("BrainrotRarity").TextColor3 = brainrotData.Color
    display:WaitForChild("Icon").Image = brainrotData.Icon
    display:WaitForChild("ScoreFrame"):WaitForChild("Score").Text = tostring(score)
    
    -- Adicionar glow se for raro ou melhor
    if brainrotData.Glow then
        self:AddGlowEffect(display)
    end
end

function BrainrotDashboard:AddGlowEffect(frame)
    local glow = Instance.new("ImageLabel")
    glow.Name = "GlowEffect"
    glow.Size = UDim2.new(1, 20, 1, 20)
    glow.Position = UDim2.new(0, -10, 0, -10)
    glow.BackgroundTransparency = 1
    glow.Image = "rbxassetid://10734941672"
    glow.ImageColor3 = BRAINROT_DATA.EPIC.Color
    glow.ImageTransparency = 0.7
    glow.ZIndex = -1
    
    local rotation = 0
    local connection = RunService.RenderStepped:Connect(function(delta)
        rotation = (rotation + 20 * delta) % 360
        glow.Rotation = rotation
    end)
    
    glow.Parent = frame
    self.glowConnection = connection
end

function BrainrotDashboard:ToggleInvisibility()
    if self.isInvisible or os.time() < self.cooldownEndTime then
        return
    end
    
    -- Ativar invisibilidade
    self.isInvisible = true
    self.statusText.Text = "ON"
    self.statusIndicator.BackgroundColor3 = CONFIG.THEME.SUCCESS
    self.invisibilityButton.Text = "ATIVADO"
    self.invisibilityButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
    
    -- Aplicar efeito visual localmente
    self:ApplyInvisibilityEffect(true)
    
    -- Configurar duração
    task.delay(CONFIG.INVISIBILITY_DURATION, function()
        self:DeactivateInvisibility()
    end)
    
    -- Iniciar cooldown
    self:StartCooldown()
end

function BrainrotDashboard:DeactivateInvisibility()
    if not self.isInvisible then return end
    
    self.isInvisible = false
    self.statusText.Text = "OFF"
    self.statusIndicator.BackgroundColor3 = CONFIG.THEME.DANGER
    self.invisibilityButton.Text = "ATIVAR"
    self.invisibilityButton.BackgroundColor3 = CONFIG.THEME.PRIMARY
    
    -- Remover efeito visual
    self:ApplyInvisibilityEffect(false)
end

function BrainrotDashboard:ApplyInvisibilityEffect(active)
    local character = self.player.Character
    if not character then return end
    
    if active then
        -- Aplicar transparência
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.LocalTransparencyModifier = 0.7
            elseif part:IsA("Decal") then
                part.Transparency = 0.7
            end
        end
        
        -- Adicionar partículas
        local particles = Instance.new("ParticleEmitter")
        particles.Name = "InvisibilityParticles"
        particles.Size = NumberSequence.new(0.5)
        particles.Transparency = NumberSequence.new(0.7)
        particles.Lifetime = NumberRange.new(1, 2)
        particles.Rate = 20
        particles.Speed = NumberRange.new(2)
        particles.Color = ColorSequence.new(Color3.new(1, 1, 1))
        particles.Parent = character:FindFirstChild("HumanoidRootPart") or character.PrimaryPart
    else
        -- Remover transparência
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.LocalTransparencyModifier = 0
            elseif part:IsA("Decal") then
                part.Transparency = 0
            end
        end
        
        -- Remover partículas
        local particles = character:FindFirstChild("InvisibilityParticles")
        if particles then
            particles:Destroy()
        end
    end
end

function BrainrotDashboard:StartCooldown()
    self.cooldownEndTime = os.time() + CONFIG.INVISIBILITY_COOLDOWN
    
    -- Animação de cooldown
    local startTime = os.time()
    local endTime = self.cooldownEndTime
    
    local connection = RunService.Heartbeat:Connect(function()
        local currentTime = os.time()
        local elapsed = currentTime - startTime
        local total = endTime - startTime
        
        if currentTime >= endTime then
            self.cooldownFill.Size = UDim2.new(1, 0, 1, 0)
            connection:Disconnect()
            return
        end
        
        local progress = elapsed / total
        self.cooldownFill.Size = UDim2.new(progress, 0, 1, 0)
    end)
end

function BrainrotDashboard:TeleportToServer()
    -- ID do servidor alvo (substitua pelo ID do seu jogo)
    local PLACE_ID = game.PlaceId -- Usa o mesmo jogo por padrão
    
    -- Mostrar loading
    self.teleportLoading.Visible = true
    self.teleportLoading.ImageTransparency = 0
    self.teleportButton.Text = "TELEPORTANDO..."
    
    -- Animar loading
    local rotation = 0
    local connection = RunService.RenderStepped:Connect(function(delta)
        rotation = (rotation + 360 * delta) % 360
        self.teleportLoading.Rotation = rotation
    end)
    
    -- Tentar teleportar
    local success, errorMessage = pcall(function()
        TeleportService:Teleport(PLACE_ID, self.player)
    end)
    
    connection:Disconnect()
    
    if not success then
        warn("Erro no teleporte:", errorMessage)
        
        -- Resetar botão
        self.teleportLoading.Visible = false
        self.teleportButton.Text = "🚀 TELEPORTAR PARA SERVIDOR"
        
        -- Most
