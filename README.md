-- ==========================================
-- TR4DICTVERS - LYNX STYLE UI
-- Tema: Elegant Blue & White
-- ==========================================

local player = game.Players.LocalPlayer
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

-- GANTI LINK INI DENGAN LINK FOTO LOGO LU
local LOGO_URL = "https://files.catbox.moe/nqangg.png" 

-- Hapus UI lama
if game.CoreGui:FindFirstChild("Tr4dictVerse_UI") then
    game.CoreGui:FindFirstChild("Tr4dictVerse_UI"):Destroy()
end

-- Warna Tema
local Theme = {
    Background = Color3.fromRGB(15, 20, 30), -- Biru sangat gelap (hampir hitam)
    Sidebar = Color3.fromRGB(10, 15, 25),     -- Biru lebih gelap buat menu kiri
    Accent = Color3.fromRGB(0, 150, 255),     -- Biru Nyala
    Text = Color3.fromRGB(255, 255, 255),     -- Putih
    TextDim = Color3.fromRGB(150, 150, 160)   -- Abu-abu terang
}

-- 1. SCREEN GUI UTAMA
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Tr4dictVerse_UI"
ScreenGui.Parent = game.CoreGui
ScreenGui.ResetOnSpawn = false

-- 2. MAIN FRAME (Ukuran lebih lebar buat 2 kolom)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 500, 0, 320)
MainFrame.Position = UDim2.new(0.5, -250, 0.5, -160) 
MainFrame.BackgroundColor3 = Theme.Background
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui
MainFrame.Visible = false

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Theme.Accent
UIStroke.Thickness = 1.5
UIStroke.Parent = MainFrame

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

-- 3. SIDEBAR (Menu Kiri)
local Sidebar = Instance.new("Frame")
Sidebar.Name = "Sidebar"
Sidebar.Size = UDim2.new(0, 140, 1, 0)
Sidebar.BackgroundColor3 = Theme.Sidebar
Sidebar.BorderSizePixel = 0
Sidebar.Parent = MainFrame
local SidebarCorner = Instance.new("UICorner")
SidebarCorner.CornerRadius = UDim.new(0, 8)
SidebarCorner.Parent = Sidebar

-- Judul di Sidebar
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 50)
Title.BackgroundTransparency = 1
Title.Text = "Tr4dictVerse"
Title.TextColor3 = Theme.Accent
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 20
Title.Parent = Sidebar

-- Contoh Tombol Sidebar (Main, Automation)
local function createSidebarBtn(text, yPos)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 35)
    btn.Position = UDim2.new(0.05, 0, 0, yPos)
    btn.BackgroundColor3 = Theme.Background
    btn.Text = "  " .. text
    btn.TextColor3 = Theme.Text
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 13
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.Parent = Sidebar
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 4)
    btnCorner.Parent = btn
    return btn
end

local BtnMain = createSidebarBtn("🏠 Main", 60)
local BtnAuto = createSidebarBtn("▶ Automation", 105)
local BtnTeleport = createSidebarBtn("🌐 Teleport", 150)

-- 4. CONTENT AREA (Kanan)
local ContentFrame = Instance.new("Frame")
ContentFrame.Size = UDim2.new(1, -140, 1, 0)
ContentFrame.Position = UDim2.new(0, 140, 0, 0)
ContentFrame.BackgroundTransparency = 1
ContentFrame.Parent = MainFrame

-- Header Content (Judul & Close)
local ContentTitle = Instance.new("TextLabel")
ContentTitle.Size = UDim2.new(1, -40, 0, 40)
ContentTitle.Position = UDim2.new(0, 20, 0, 10)
ContentTitle.BackgroundTransparency = 1
ContentTitle.Text = "Main Features"
ContentTitle.TextColor3 = Theme.Text
ContentTitle.Font = Enum.Font.GothamBold
ContentTitle.TextSize = 16
ContentTitle.TextXAlignment = Enum.TextXAlignment.Left
ContentTitle.Parent = ContentFrame

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -40, 0, 10)
CloseBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
CloseBtn.Text = "x"
CloseBtn.TextColor3 = Theme.Text
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 15
CloseBtn.Parent = ContentFrame
local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 4)
CloseCorner.Parent = CloseBtn

-- Fungsi Bikin Toggle/Button Fitur (Gaya LynX)
local function createFeatureToggle(text, yPos)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0.9, 0, 0, 35)
    frame.Position = UDim2.new(0.05, 0, 0, yPos)
    frame.BackgroundColor3 = Theme.Sidebar
    frame.Parent = ContentFrame
    local fCorner = Instance.new("UICorner")
    fCorner.CornerRadius = UDim.new(0, 4)
    fCorner.Parent = frame
    
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -50, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.TextColor3 = Theme.Text
    lbl.Font = Enum.Font.GothamSemibold
    lbl.TextSize = 13
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = frame
    
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 40, 0, 20)
    btn.Position = UDim2.new(1, -50, 0.5, -10)
    btn.BackgroundColor3 = Color3.fromRGB(50, 50, 50) -- OFF
    btn.Text = ""
    btn.Parent = frame
    local bCorner = Instance.new("UICorner")
    bCorner.CornerRadius = UDim.new(0, 10)
    bCorner.Parent = btn
    
    return btn, lbl
end

-- Bikin Fitur Toggle
local ToggleInstantFish = createFeatureToggle("Instant Fishing", 60)
local ToggleSkipRarity = createFeatureToggle("Skip Rarity", 105)
local ToggleAutoSell = createFeatureToggle("Auto Sell", 150)
local ToggleEquipRod = createFeatureToggle("Auto Equip Rod", 195) setupToggle(ToggleEquipRod)
local ToggleBlatant = createFeatureToggle("Blatant Mode (2x Notif)", 240) setupToggle(ToggleBlatant)

-- Logic Toggle
local function setupToggle(toggleBtn)
    local state = false
    toggleBtn.MouseButton1Click:Connect(function()
        state = not state
        if state then
            TweenService:Create(toggleBtn, TweenInfo.new(0.2), {BackgroundColor3 = Theme.Accent}):Play()
        else
            TweenService:Create(toggleBtn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(50, 50, 50)}):Play()
        end
    end)
end
setupToggle(ToggleInstantFish)
setupToggle(ToggleSkipRarity)
setupToggle(ToggleAutoSell)

-- 5. TOMBOL BUKA MENU (PAKAI GAMBAR LOGO)
local OpenBtn = Instance.new("ImageButton") -- Pakai ImageButton, bukan TextButton
OpenBtn.Size = UDim2.new(0, 60, 0, 60)
OpenBtn.Position = UDim2.new(0, 20, 0.5, -30) 
OpenBtn.BackgroundColor3 = Theme.Background
OpenBtn.Image = LOGO_URL -- Masukin link foto di sini
OpenBtn.ScaleType = Enum.ScaleType.Fit
OpenBtn.Parent = ScreenGui
OpenBtn.Draggable = true

local OpenCorner = Instance.new("UICorner")
OpenCorner.CornerRadius = UDim.new(0, 30) 
OpenCorner.Parent = OpenBtn

local OpenStroke = Instance.new("UIStroke")
OpenStroke.Color = Theme.Accent
OpenStroke.Thickness = 2
OpenStroke.Parent = OpenBtn

-- 6. ANIMASI BUKA/TUTUP
local isOpen = false
OpenBtn.MouseButton1Click:Connect(function()
    isOpen = not isOpen
    if isOpen then
        MainFrame.Visible = true
        MainFrame.Size = UDim2.new(0, 0, 0, 0)
        TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Size = UDim2.new(0, 500, 0, 320)}):Play()
    else
        local tween = TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
        tween:Play()
        tween.Completed:Wait()
        MainFrame.Visible = false
    end
end)

CloseBtn.MouseButton1Click:Connect(function()
    isOpen = false
    MainFrame.Visible = false
end)

local autoEquipRodActive = false
local player = game.Players.LocalPlayer

ToggleEquipRod.MouseButton1Click:Connect(function()
    autoEquipRodActive = not autoEquipRodActive
    
    if autoEquipRodActive then
        task.spawn(function()
            while autoEquipRodActive do
                local backpack = player:FindFirstChild("Backpack")
                local char = player.Character
                
                if backpack and char then
                    for _, tool in pairs(backpack:GetChildren()) do
                        if tool:IsA("Tool") and (string.find(tool.Name, "Rod") or string.find(tool.Name, "Batang")) then
                            tool.Parent = char
                            break
                        end
                    end
                end
                
                task.wait(1)
            end
        end)
    end
end)

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local net = ReplicatedStorage:WaitForChild("Packages"):WaitForChild("_Index"):WaitForChild("sleitnick_net@0.2.0").net

-- Ambil remote yang dibutuhin
local equipRemote = net:WaitForChild("RE/EquipToolFromHotbar")
local chargeRemote = net:WaitForChild("RF/ChargeFishingRod")
local startRemote = net:WaitForChild("RF/RequestFishingMinigameStarted")
local completeRemote = net:WaitForChild("RE/FishingCompleted")

local blatantActive = false

ToggleBlatant.MouseButton1Click:Connect(function()
    blatantActive = not blatantActive
    
    if blatantActive then
        task.spawn(function()
            while blatantActive do
                pcall(function()
                    equipRemote:FireServer()
                    
                    chargeRemote:InvokeServer(1)
                    
                    startRemote:InvokeServer(1, 1)
                    
                    completeRemote:FireServer()
                    task.wait(0.05)
                    completeRemote:FireServer()
                end)
                task.wait(0.1)
            end
        end)
    end
end)