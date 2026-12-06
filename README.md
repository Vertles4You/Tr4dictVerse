-- ==========================================
-- TR4DICTVERS - ROBLOX UI (FISH IT)
-- Tema: Monochrome Glitch / Cyber Anime
-- ==========================================

local player = game.Players.LocalPlayer
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

-- Hapus UI lama jika ada
if game.CoreGui:FindFirstChild("Tr4dictVerse_UI") then
    game.CoreGui:FindFirstChild("Tr4dictVerse_UI"):Destroy()
end

-- 1. SCREEN GUI UTAMA
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Tr4dictVerse_UI"
ScreenGui.Parent = game.CoreGui
ScreenGui.ResetOnSpawn = false

-- 2. MAIN FRAME (Latar Belakang Menu)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 320, 0, 420)
MainFrame.Position = UDim2.new(0.5, -160, 0.5, -210) 
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15) -- Hitam pekat
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui
MainFrame.Visible = false

-- Garis tepi putih (UIStroke)
local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(255, 255, 255) -- Putih
UIStroke.Thickness = 2
UIStroke.Parent = MainFrame

-- Sudut agak tajam (cyber vibe)
local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 4)
UICorner.Parent = MainFrame

-- 3. HEADER / JUDUL (Glitch Style)
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, 0, 0, 60)
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Title.BackgroundTransparency = 0.2
Title.Text = "Tr4dictVerse"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.SourceSansBold -- Font agak tegas
Title.TextSize = 32
Title.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 4)
TitleCorner.Parent = Title

-- Garis bawah header
local HeaderLine = Instance.new("Frame")
HeaderLine.Size = UDim2.new(1, 0, 0, 2)
HeaderLine.Position = UDim2.new(0, 0, 0, 60)
HeaderLine.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
HeaderLine.BorderSizePixel = 0
HeaderLine.Parent = MainFrame

-- 4. TOMBOL CLOSE (X)
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -40, 0, 15)
CloseBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
CloseBtn.Font = Enum.Font.SourceSansBold
CloseBtn.TextSize = 18
CloseBtn.Parent = MainFrame
local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 4)
CloseCorner.Parent = CloseBtn

-- 5. FUNGSI BIKIN TOMBOL
local function createButton(text, yPos)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.85, 0, 0, 45)
    btn.Position = UDim2.new(0.075, 0, 0, yPos)
    btn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    btn.Text = text
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.SourceSansBold
    btn.TextSize = 18
    btn.Parent = MainFrame
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 4)
    btnCorner.Parent = btn
    
    local btnStroke = Instance.new("UIStroke")
    btnStroke.Color = Color3.fromRGB(100, 100, 100) -- Abu-abu
    btnStroke.Thickness = 1.5
    btnStroke.Parent = btn
    
    -- Efek Hover / Klik
    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(50, 50, 50), TextColor3 = Color3.fromRGB(0, 255, 255)}):Play()
        btnStroke.Color = Color3.fromRGB(0, 255, 255) -- Biru nyala saat hover
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(25, 25, 25), TextColor3 = Color3.fromRGB(255, 255, 255)}):Play()
        btnStroke.Color = Color3.fromRGB(100, 100, 100)
    end)
    
    return btn
end

-- Bikin tombol-tombolnya
local AutoFishBtn = createButton("> Toggle Auto Fish", 90)
local AutoSellBtn = createButton("> Toggle Auto Sell", 150)
local AutoBuyBtn = createButton("> Toggle Auto Buy Rod", 210)
local StatusLbl = Instance.new("TextLabel")

-- 6. STATUS TEXT (Bawah)
StatusLbl.Size = UDim2.new(0.85, 0, 0, 40)
StatusLbl.Position = UDim2.new(0.075, 0, 1, -60)
StatusLbl.BackgroundTransparency = 1
StatusLbl.Text = "Status: Tr4dictVerse Loaded."
StatusLbl.TextColor3 = Color3.fromRGB(150, 150, 150) -- Abu terang
StatusLbl.Font = Enum.Font.Code -- Font ala coding
StatusLbl.TextSize = 14
StatusLbl.TextXAlignment = Enum.TextXAlignment.Left
StatusLbl.Parent = MainFrame

-- 7. TOMBOL BUKA MENU (Floating Button)
local OpenBtn = Instance.new("TextButton")
OpenBtn.Size = UDim2.new(0, 60, 0, 60)
OpenBtn.Position = UDim2.new(0, 20, 0.5, -30) 
OpenBtn.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
OpenBtn.Text = "TV"
OpenBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
OpenBtn.Font = Enum.Font.SourceSansBold
OpenBtn.TextSize = 24
OpenBtn.Parent = ScreenGui
OpenBtn.Draggable = true

local OpenCorner = Instance.new("UICorner")
OpenCorner.CornerRadius = UDim.new(0, 30) -- Bulat penuh
OpenCorner.Parent = OpenBtn

local OpenStroke = Instance.new("UIStroke")
OpenStroke.Color = Color3.fromRGB(255, 255, 255)
OpenStroke.Thickness = 2
OpenStroke.Parent = OpenBtn

-- 8. LOGIKA ANIMASI BUKA/TUTUP
local isOpen = false
OpenBtn.MouseButton1Click:Connect(function()
    isOpen = not isOpen
    if isOpen then
        MainFrame.Visible = true
        MainFrame.Size = UDim2.new(0, 0, 0, 0)
        TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {Size = UDim2.new(0, 320, 0, 420)}):Play()
    else
        local tween = TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {Size = UDim2.new(0, 0, 0, 0)})
        tween:Play()
        tween.Completed:Wait()
        MainFrame.Visible = false
    end
end)

CloseBtn.MouseButton1Click:Connect(function()
    isOpen = false
    MainFrame.Visible = false
end)

-- 9. LOGIKA TOMBOL (DUMMY)
local autoFishEnabled = false
AutoFishBtn.MouseButton1Click:Connect(function()
    autoFishEnabled = not autoFishEnabled
    if autoFishEnabled then
        AutoFishBtn.Text = "> Auto Fish: [ON]"
        AutoFishBtn.TextColor3 = Color3.fromRGB(0, 255, 100)
        StatusLbl.Text = "Status: Auto Fishing..."
    else
        AutoFishBtn.Text = "> Toggle Auto Fish"
        AutoFishBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        StatusLbl.Text = "Status: Auto Fish OFF"
    end
end)

-- 10. NOTIFIKASI LOADING (Glitch Style)
local Notif = Instance.new("TextLabel")
Notif.Size = UDim2.new(0, 250, 0, 40)
Notif.Position = UDim2.new(0.5, -125, 0, -50)
Notif.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Notif.Text = "Tr4dictVerse Injected!"
Notif.TextColor3 = Color3.fromRGB(0, 0, 0)
Notif.Font = Enum.Font.SourceSansBold
Notif.TextSize = 16
Notif.Parent = ScreenGui
local NotifCorner = Instance.new("UICorner")
NotifCorner.CornerRadius = UDim.new(0, 4)
NotifCorner.Parent = Notif

TweenService:Create(Notif, TweenInfo.new(0.5), {Position = UDim2.new(0.5, -125, 0, 50)}):Play()
task.delay(3, function()
    local hideTween = TweenService:Create(Notif, TweenInfo.new(0.5), {Position = UDim2.new(0.5, -125, 0, -50)})
    hideTween:Play()
    hideTween.Completed:Wait()
    Notif:Destroy()
end)