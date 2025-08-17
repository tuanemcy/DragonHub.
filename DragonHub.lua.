-- DragonHub by ZAKSZTA
-- GUI nền rồng + full tính năng (AutoFarm, AutoDiamond, AutoCollect, ESP, Teleport, Speed, Fly)

-- 🐉 Logo Rồng
local dragonLogoId = "rbxassetid://ZAKSZTA" -- đổi ZAKSZTA thành ID số decal/ảnh rồng của bạn

-- UI Library
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("🐉 DragonHub - ZAKSZTA", "DarkTheme")

-- Tabs
local Main = Window:NewTab("Main")
local Farm = Window:NewTab("Farm")
local ESP = Window:NewTab("ESP")
local Move = Window:NewTab("Movement")
local Scanner = Window:NewTab("Scanner")

-- Tables
local FarmTargets, ChestTargets, DiamondTargets = {}, {}, {}

------------------------------------------------
-- MAIN TAB
------------------------------------------------
Main:NewLabel("🐉 Welcome to DragonHub by ZAKSZTA")
Main:NewLabel("Logo: "..dragonLogoId)

------------------------------------------------
-- FARM TAB
------------------------------------------------
local autoFarm, autoDiamonds, autoCollect = false, false, false

Farm:NewToggle("Auto Farm Mobs", "Tự động đánh quái", function(state) autoFarm = state end)
Farm:NewToggle("Auto Collect Items", "Tự nhặt item", function(state) autoCollect = state end)
Farm:NewToggle("Auto Farm Diamonds", "Tự farm kim cương", function(state) autoDiamonds = state end)

-- Loop Auto Farm
spawn(function()
    while task.wait(0.5) do
        if autoFarm and game.Players.LocalPlayer.Character then
            for _, mob in pairs(FarmTargets) do
                pcall(function()
                    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame =
                        mob.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3)
                end)
            end
        end
    end
end)

-- Loop Auto Collect
spawn(function()
    while task.wait(1) do
        if autoCollect then
            for _, item in pairs(ChestTargets) do
                pcall(function() firetouchinterest(game.Players.LocalPlayer.Character.HumanoidRootPart, item, 0) end)
            end
        end
    end
end)

-- Loop Auto Diamonds
spawn(function()
    while task.wait(1) do
        if autoDiamonds then
            for _, dia in pairs(DiamondTargets) do
                pcall(function()
                    game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = dia.CFrame
                end)
            end
        end
    end
end)

------------------------------------------------
-- ESP TAB
------------------------------------------------
local espEnabled = {Mob=false, Chest=false, Diamond=false}
local function createBillboard(obj, text, color)
    if obj:FindFirstChild("DragonHubESP") then return end
    local billboard = Instance.new("BillboardGui", obj)
    billboard.Name = "DragonHubESP"
    billboard.Size = UDim2.new(0,100,0,40)
    billboard.AlwaysOnTop = true
    local label = Instance.new("TextLabel", billboard)
    label.Size = UDim2.new(1,0,1,0)
    label.Text = text
    label.TextColor3 = color
    label.BackgroundTransparency = 1
end

ESP:NewToggle("ESP Mobs", "Hiện quái", function(state) espEnabled.Mob = state end)
ESP:NewToggle("ESP Chests", "Hiện rương", function(state) espEnabled.Chest = state end)
ESP:NewToggle("ESP Diamonds", "Hiện kim cương", function(state) espEnabled.Diamond = state end)

spawn(function()
    while task.wait(1) do
        if espEnabled.Mob then
            for _,mob in pairs(FarmTargets) do createBillboard(mob, "[MOB]", Color3.fromRGB(255,0,0)) end
        end
        if espEnabled.Chest then
            for _,chest in pairs(ChestTargets) do createBillboard(chest, "[CHEST]", Color3.fromRGB(255,255,0)) end
        end
        if espEnabled.Diamond then
            for _,dia in pairs(DiamondTargets) do createBillboard(dia, "[DIAMOND]", Color3.fromRGB(0,255,255)) end
        end
    end
end)

------------------------------------------------
-- MOVEMENT TAB
------------------------------------------------
Move:NewSlider("WalkSpeed", "Đi nhanh", 16, 200, 16, function(val)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = val
end)

Move:NewSlider("JumpPower", "Nhảy cao", 50, 200, 50, function(val)
    game.Players.LocalPlayer.Character.Humanoid.JumpPower = val
end)

Move:NewButton("Fly (E để bật/tắt)", "Bay", function()
    loadstring(game:HttpGet("https://pastebin.com/raw/YSL3xKYU"))()
end)

------------------------------------------------
-- SCANNER TAB
------------------------------------------------
Scanner:NewButton("Scan Mobs", "Tìm quái trong workspace", function()
    FarmTargets = {}
    for _,obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Model") and obj:FindFirstChild("Humanoid") then
            table.insert(FarmTargets, obj)
        end
    end
    Library:Notify("Đã quét "..#FarmTargets.." mobs!")
end)

Scanner:NewButton("Scan Chests", "Tìm rương", function()
    ChestTargets = {}
    for _,obj in pairs(workspace:GetDescendants()) do
        if obj.Name:lower():find("chest") then
            table.insert(ChestTargets, obj)
        end
    end
    Library:Notify("Đã quét "..#ChestTargets.." chests!")
end)

Scanner:NewButton("Scan Diamonds", "Tìm kim cương", function()
    DiamondTargets = {}
    for _,obj in pairs(workspace:GetDescendants()) do
        if obj.Name:lower():find("diamond") then
            table.insert(DiamondTargets, obj)
        end
    end
    Library:Notify("Đã quét "..#DiamondTargets.." diamonds!")
end)
