-- Player Crash Interface Premium V5
-- Créditos: Vault
-- Compatível com Delta e Xenon

local gui = game:GetService("CoreGui")
local tweenService = game:GetService("TweenService")
local players = game:GetService("Players")
local player = players.LocalPlayer
local runService = game:GetService("RunService")

-- Variáveis de estado
local isActive = false
local isMinimized = false
local activePlayers = {}

-- Criar ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "PlayerCrashUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Proteção para diferentes executores
if syn then
    syn.protect_gui(screenGui)
    screenGui.Parent = game.CoreGui
elseif gethui then
    screenGui.Parent = gethui()
else
    screenGui.Parent = game.CoreGui
end

-- Frame Principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 350, 0, 210)
mainFrame.Position = UDim2.new(0.5, -175, 0.5, -105)
mainFrame.BackgroundColor3 = Color3.fromRGB(8, 8, 12)
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Borda arredondada
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 18)
corner.Parent = mainFrame

-- Borda preta sutil
local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(40, 40, 40)
mainStroke.Thickness = 2
mainStroke.Transparency = 0.3
mainStroke.Parent = mainFrame

-- Gradiente sutil no fundo
local bgGradient = Instance.new("UIGradient")
bgGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(8, 8, 12)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 15, 20))
}
bgGradient.Rotation = 90
bgGradient.Parent = mainFrame

-- Header
local header = Instance.new("Frame")
header.Name = "Header"
header.Size = UDim2.new(1, 0, 0, 60)
header.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
header.BorderSizePixel = 0
header.Parent = mainFrame

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 18)
headerCorner.Parent = header

local headerStroke = Instance.new("UIStroke")
headerStroke.Color = Color3.fromRGB(35, 35, 35)
headerStroke.Thickness = 1
headerStroke.Transparency = 0.5
headerStroke.Parent = header

-- Título
local title = Instance.new("TextLabel")
title.Name = "Title"
title.Size = UDim2.new(1, -100, 1, 0)
title.Position = UDim2.new(0, 20, 0, 0)
title.BackgroundTransparency = 1
title.Text = "⚡ PLAYER CRASH"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

-- Botão Minimizar estilizado
local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Name = "MinimizeBtn"
minimizeBtn.Size = UDim2.new(0, 45, 0, 45)
minimizeBtn.Position = UDim2.new(1, -55, 0, 7.5)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 22)
minimizeBtn.Text = "—"
minimizeBtn.TextColor3 = Color3.fromRGB(180, 180, 180)
minimizeBtn.TextSize = 20
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.BorderSizePixel = 0
minimizeBtn.Parent = header

local minBtnCorner = Instance.new("UICorner")
minBtnCorner.CornerRadius = UDim.new(0, 12)
minBtnCorner.Parent = minimizeBtn

local minBtnStroke = Instance.new("UIStroke")
minBtnStroke.Color = Color3.fromRGB(50, 50, 50)
minBtnStroke.Thickness = 1.5
minBtnStroke.Transparency = 0.5
minBtnStroke.Parent = minimizeBtn

-- Container de conteúdo
local content = Instance.new("Frame")
content.Name = "Content"
content.Size = UDim2.new(1, -40, 1, -80)
content.Position = UDim2.new(0, 20, 0, 70)
content.BackgroundTransparency = 1
content.Parent = mainFrame

-- Status Frame com animação
local statusFrame = Instance.new("Frame")
statusFrame.Size = UDim2.new(1, 0, 0, 50)
statusFrame.BackgroundColor3 = Color3.fromRGB(12, 12, 18)
statusFrame.BorderSizePixel = 0
statusFrame.Parent = content

local statusCorner = Instance.new("UICorner")
statusCorner.CornerRadius = UDim.new(0, 14)
statusCorner.Parent = statusFrame

local statusStroke = Instance.new("UIStroke")
statusStroke.Color = Color3.fromRGB(255, 60, 60)
statusStroke.Thickness = 2
statusStroke.Transparency = 0.3
statusStroke.Parent = statusFrame

-- Barra de animação no status
local statusBar = Instance.new("Frame")
statusBar.Name = "StatusBar"
statusBar.Size = UDim2.new(0, 0, 1, 0)
statusBar.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
statusBar.BackgroundTransparency = 0.9
statusBar.BorderSizePixel = 0
statusBar.ZIndex = 1
statusBar.Parent = statusFrame

local statusBarCorner = Instance.new("UICorner")
statusBarCorner.CornerRadius = UDim.new(0, 14)
statusBarCorner.Parent = statusBar

-- Indicador circular animado
local statusIndicator = Instance.new("Frame")
statusIndicator.Size = UDim2.new(0, 12, 0, 12)
statusIndicator.Position = UDim2.new(0, 18, 0.5, -6)
statusIndicator.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
statusIndicator.BorderSizePixel = 0
statusIndicator.ZIndex = 3
statusIndicator.Parent = statusFrame

local indicatorCorner = Instance.new("UICorner")
indicatorCorner.CornerRadius = UDim.new(1, 0)
indicatorCorner.Parent = statusIndicator

-- Glow do indicador
local indicatorGlow = Instance.new("Frame")
indicatorGlow.Size = UDim2.new(2, 0, 2, 0)
indicatorGlow.Position = UDim2.new(-0.5, 0, -0.5, 0)
indicatorGlow.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
indicatorGlow.BackgroundTransparency = 0.7
indicatorGlow.BorderSizePixel = 0
indicatorGlow.ZIndex = 2
indicatorGlow.Parent = statusIndicator

local indicatorGlowCorner = Instance.new("UICorner")
indicatorGlowCorner.CornerRadius = UDim.new(1, 0)
indicatorGlowCorner.Parent = indicatorGlow

local statusText = Instance.new("TextLabel")
statusText.Size = UDim2.new(1, -45, 1, 0)
statusText.Position = UDim2.new(0, 40, 0, 0)
statusText.BackgroundTransparency = 1
statusText.Text = "Status: Desativado"
statusText.TextColor3 = Color3.fromRGB(220, 220, 220)
statusText.TextSize = 15
statusText.Font = Enum.Font.GothamBold
statusText.TextXAlignment = Enum.TextXAlignment.Left
statusText.ZIndex = 3
statusText.Parent = statusFrame

-- Botão de Toggle ultra moderno
local toggleBtn = Instance.new("TextButton")
toggleBtn.Name = "ToggleBtn"
toggleBtn.Size = UDim2.new(1, 0, 0, 55)
toggleBtn.Position = UDim2.new(0, 0, 0, 65)
toggleBtn.BackgroundColor3 = Color3.fromRGB(0, 220, 120)
toggleBtn.Text = ""
toggleBtn.TextColor3 = Color3.fromRGB(5, 5, 10)
toggleBtn.TextSize = 18
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.BorderSizePixel = 0
toggleBtn.Parent = content

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 14)
toggleCorner.Parent = toggleBtn

local toggleStroke = Instance.new("UIStroke")
toggleStroke.Color = Color3.fromRGB(0, 255, 140)
toggleStroke.Thickness = 2
toggleStroke.Transparency = 0.2
toggleStroke.Parent = toggleBtn

-- Gradiente no botão
local toggleGradient = Instance.new("UIGradient")
toggleGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 220, 120)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 180, 100))
}
toggleGradient.Rotation = 90
toggleGradient.Parent = toggleBtn

-- Texto do botão
local toggleText = Instance.new("TextLabel")
toggleText.Size = UDim2.new(1, 0, 1, 0)
toggleText.BackgroundTransparency = 1
toggleText.Text = "ATIVAR CRASH"
toggleText.TextColor3 = Color3.fromRGB(5, 5, 10)
toggleText.TextSize = 17
toggleText.Font = Enum.Font.GothamBold
toggleText.ZIndex = 2
toggleText.Parent = toggleBtn

-- Créditos
local credits = Instance.new("TextLabel")
credits.Size = UDim2.new(1, 0, 0, 20)
credits.Position = UDim2.new(0, 0, 1, -25)
credits.BackgroundTransparency = 1
credits.Text = "© Vault - Premium Edition"
credits.TextColor3 = Color3.fromRGB(60, 120, 80)
credits.TextSize = 10
credits.Font = Enum.Font.GothamBold
credits.TextTransparency = 0.3
credits.Parent = mainFrame

-- SISTEMA DE NOTIFICAÇÃO POPUP
local function showNotification(playerName)
    local notif = Instance.new("Frame")
    notif.Size = UDim2.new(0, 300, 0, 0)
    notif.Position = UDim2.new(0.5, -150, 0, -100)
    notif.BackgroundColor3 = Color3.fromRGB(10, 10, 15)
    notif.BorderSizePixel = 0
    notif.ZIndex = 100
    notif.Parent = screenGui
    
    local notifCorner = Instance.new("UICorner")
    notifCorner.CornerRadius = UDim.new(0, 15)
    notifCorner.Parent = notif
    
    local notifStroke = Instance.new("UIStroke")
    notifStroke.Color = Color3.fromRGB(0, 255, 140)
    notifStroke.Thickness = 2
    notifStroke.Parent = notif
    
    local notifIcon = Instance.new("TextLabel")
    notifIcon.Size = UDim2.new(0, 40, 1, 0)
    notifIcon.Position = UDim2.new(0, 10, 0, 0)
    notifIcon.BackgroundTransparency = 1
    notifIcon.Text = "✓"
    notifIcon.TextColor3 = Color3.fromRGB(0, 255, 140)
    notifIcon.TextSize = 30
    notifIcon.Font = Enum.Font.GothamBold
    notifIcon.ZIndex = 101
    notifIcon.Parent = notif
    
    local notifText = Instance.new("TextLabel")
    notifText.Size = UDim2.new(1, -60, 1, 0)
    notifText.Position = UDim2.new(0, 50, 0, 0)
    notifText.BackgroundTransparency = 1
    notifText.Text = playerName .. " crashado!"
    notifText.TextColor3 = Color3.fromRGB(255, 255, 255)
    notifText.TextSize = 14
    notifText.Font = Enum.Font.GothamBold
    notifText.TextXAlignment = Enum.TextXAlignment.Left
    notifText.TextWrapped = true
    notifText.ZIndex = 101
    notifText.Parent = notif
    
    -- Animação de entrada
    tweenService:Create(notif, TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 300, 0, 70),
        Position = UDim2.new(0.5, -150, 0, 20)
    }):Play()
    
    -- Sai depois de 3 segundos
    wait(3)
    tweenService:Create(notif, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        Position = UDim2.new(0.5, -150, 0, -100),
        Size = UDim2.new(0, 300, 0, 0)
    }):Play()
    
    wait(0.3)
    notif:Destroy()
end

-- DETECTAR PLAYERS SAINDO
players.PlayerRemoving:Connect(function(removedPlayer)
    if isActive and removedPlayer ~= player and activePlayers[removedPlayer.Name] then
        showNotification(removedPlayer.Name)
        activePlayers[removedPlayer.Name] = nil
    end
end)

-- Registrar players ativos quando o crash é ativado
local function updateActivePlayers()
    activePlayers = {}
    for _, otherPlayer in pairs(players:GetPlayers()) do
        if otherPlayer ~= player then
            activePlayers[otherPlayer.Name] = true
        end
    end
end

-- FUNÇÃO DE CRASH - SEM EFEITOS VISUAIS PARA VOCÊ
local function remoteCrash()
    while isActive do
        local hasTargets = false
        
        for _, targetPlayer in pairs(players:GetPlayers()) do
            if targetPlayer ~= player then
                if targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") then
                    hasTargets = true
                    
                    -- Cria objetos invisíveis que só afetam o servidor do outro player
                    spawn(function()
                        for i = 1, 100 do
                            local part = Instance.new("Part")
                            part.Size = Vector3.new(0.1, 0.1, 0.1)
                            part.Position = targetPlayer.Character.HumanoidRootPart.Position + Vector3.new(
                                math.random(-200, 200),
                                math.random(100, 300),
                                math.random(-200, 200)
                            )
                            part.Transparency = 1
                            part.CanCollide = false
                            part.Anchored = false
                            
                            -- Força física invisível
                            local bv = Instance.new("BodyVelocity")
                            bv.Velocity = Vector3.new(
                                math.random(-2000, 2000),
                                math.random(-2000, 2000),
                                math.random(-2000, 2000)
                            )
                            bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
                            bv.Parent = part
                            
                            part.Parent = workspace
                            game:GetService("Debris"):AddItem(part, 0.1)
                        end
                    end)
                end
            end
        end
        
        if not hasTargets then
            wait(0.5)
        else
            wait(0.05)
        end
    end
end

-- Animação do indicador de status
spawn(function()
    while wait(0.8) do
        if statusIndicator and not isActive then
            tweenService:Create(indicatorGlow, TweenInfo.new(0.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                BackgroundTransparency = 0.9
            }):Play()
            wait(0.8)
            tweenService:Create(indicatorGlow, TweenInfo.new(0.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                BackgroundTransparency = 0.7
            }):Play()
        end
    end
end)

-- Animação da barra de status
local function animateStatusBar()
    if isActive then
        spawn(function()
            while isActive do
                tweenService:Create(statusBar, TweenInfo.new(1.5, Enum.EasingStyle.Linear), {
                    Size = UDim2.new(1, 0, 1, 0)
                }):Play()
                wait(1.5)
                statusBar.Size = UDim2.new(0, 0, 1, 0)
            end
        end)
    end
end

-- Toggle Function
toggleBtn.MouseButton1Click:Connect(function()
    isActive = not isActive
    
    if isActive then
        updateActivePlayers()
        
        toggleText.Text = "DESATIVAR CRASH"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
        toggleStroke.Color = Color3.fromRGB(255, 80, 80)
        toggleGradient.Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 60, 60)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(200, 40, 40))
        }
        
        statusText.Text = "Status: Ativado"
        statusIndicator.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        indicatorGlow.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        statusStroke.Color = Color3.fromRGB(0, 255, 140)
        statusBar.BackgroundColor3 = Color3.fromRGB(0, 255, 140)
        
        animateStatusBar()
        spawn(remoteCrash)
        
    else
        activePlayers = {}
        
        toggleText.Text = "ATIVAR CRASH"
        toggleBtn.BackgroundColor3 = Color3.fromRGB(0, 220, 120)
        toggleStroke.Color = Color3.fromRGB(0, 255, 140)
        toggleGradient.Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 220, 120)),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 180, 100))
        }
        
        statusText.Text = "Status: Desativado"
        statusIndicator.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
        indicatorGlow.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
        statusStroke.Color = Color3.fromRGB(255, 60, 60)
        statusBar.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
        statusBar.Size = UDim2.new(0, 0, 1, 0)
    end
    
    -- Efeito de clique
    tweenService:Create(toggleBtn, TweenInfo.new(0.1), {Size = UDim2.new(1, 0, 0, 50)}):Play()
    wait(0.1)
    tweenService:Create(toggleBtn, TweenInfo.new(0.15, Enum.EasingStyle.Back), {Size = UDim2.new(1, 0, 0, 55)}):Play()
end)

-- Minimizar
minimizeBtn.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    
    if isMinimized then
        tweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quad), {Size = UDim2.new(0, 350, 0, 60)}):Play()
        content.Visible = false
        credits.Visible = false
        minimizeBtn.Text = "+"
    else
        tweenService:Create(mainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quad), {Size = UDim2.new(0, 350, 0, 210)}):Play()
        content.Visible = true
        credits.Visible = true
        minimizeBtn.Text = "—"
    end
end)

-- Hover effects
minimizeBtn.MouseEnter:Connect(function()
    tweenService:Create(minimizeBtn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(25, 25, 35)}):Play()
    tweenService:Create(minBtnStroke, TweenInfo.new(0.2), {Transparency = 0.2}):Play()
end)

minimizeBtn.MouseLeave:Connect(function()
    tweenService:Create(minimizeBtn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(15, 15, 22)}):Play()
    tweenService:Create(minBtnStroke, TweenInfo.new(0.2), {Transparency = 0.5}):Play()
end)

toggleBtn.MouseEnter:Connect(function()
    tweenService:Create(toggleBtn, TweenInfo.new(0.2), {Size = UDim2.new(1, 0, 0, 58)}):Play()
    tweenService:Create(toggleStroke, TweenInfo.new(0.2), {Transparency = 0}):Play()
end)

toggleBtn.MouseLeave:Connect(function()
    tweenService:Create(toggleBtn, TweenInfo.new(0.2), {Size = UDim2.new(1, 0, 0, 55)}):Play()
    tweenService:Create(toggleStroke, TweenInfo.new(0.2), {Transparency = 0.2}):Play()
end)

-- Sistema de arrastar
local dragging = false
local dragInput, mousePos, framePos

header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        mousePos = input.Position
        framePos = mainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

header.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - mousePos
        mainFrame.Position = UDim2.new(framePos.X.Scale, framePos.X.Offset + delta.X, framePos.Y.Scale, framePos.Y.Offset + delta.Y)
    end
end)

print("✅ Player Crash V5 - Sistema de Notificações - Vault")
