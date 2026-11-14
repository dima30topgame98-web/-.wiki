local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

local wallbangEnabled = false
local antiKickEnabled = true
local antiKnockbackEnabled = true -- Новая функция (включена по умолчанию)
local isMinimized = false

-- ================= GUI =================
local gui = Instance.new("ScreenGui")
gui.Name = "ToggleBox"
gui.ResetOnSpawn = false
pcall(function() gui.Parent = game:GetService("CoreGui") end)
if not gui.Parent then gui.Parent = player:WaitForChild("PlayerGui") end

local box = Instance.new("Frame")
box.Size = UDim2.new(0, 220, 0, 290)
box.Position = UDim2.new(0.5, -110, 0.5, -145)
box.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
box.BorderSizePixel = 0
box.Active = true
box.Draggable = true
box.Parent = gui
Instance.new("UICorner", box).CornerRadius = UDim.new(0, 8)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -30, 0, 30)
title.BackgroundTransparency = 1
title.Text = "Menu (INSERT to hide)"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.Parent = box

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Size = UDim2.new(0, 20, 0, 20)
minimizeBtn.Position = UDim2.new(1, -25, 0, 5)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
minimizeBtn.BorderSizePixel = 0
minimizeBtn.Text = "–"
minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.TextSize = 16
minimizeBtn.Parent = box
Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(0, 4)

-- ================= ВКЛАДКИ =================
local tabCombat = Instance.new("TextButton")
tabCombat.Size = UDim2.new(0.5, -20, 0, 25)
tabCombat.Position = UDim2.new(0, 15, 0, 30)
tabCombat.BackgroundColor3 = Color3.fromRGB(60, 120, 220)
tabCombat.Text = "Combat"
tabCombat.TextColor3 = Color3.fromRGB(255, 255, 255)
tabCombat.Font = Enum.Font.GothamBold
tabCombat.TextSize = 12
tabCombat.Parent = box
Instance.new("UICorner", tabCombat).CornerRadius = UDim.new(0, 4)

local tabPlayer = Instance.new("TextButton")
tabPlayer.Size = UDim2.new(0.5, -20, 0, 25)
tabPlayer.Position = UDim2.new(0.5, 5, 0, 30)
tabPlayer.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
tabPlayer.Text = "Player"
tabPlayer.TextColor3 = Color3.fromRGB(255, 255, 255)
tabPlayer.Font = Enum.Font.GothamBold
tabPlayer.TextSize = 12
tabPlayer.Parent = box
Instance.new("UICorner", tabPlayer).CornerRadius = UDim.new(0, 4)

-- ================= ФРЕЙМ: COMBAT =================
local combatFrame = Instance.new("Frame")
combatFrame.Size = UDim2.new(1, -30, 0, 200)
combatFrame.Position = UDim2.new(0, 15, 0, 65)
combatFrame.BackgroundTransparency = 1
combatFrame.Parent = box

local fireLabel = Instance.new("TextLabel")
fireLabel.Size = UDim2.new(0, 120, 0, 20)
fireLabel.Position = UDim2.new(0, 0, 0, 0)
fireLabel.BackgroundTransparency = 1
fireLabel.Text = "Fire Rate (sec):"
fireLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
fireLabel.Font = Enum.Font.Gotham
fireLabel.TextSize = 12
fireLabel.TextXAlignment = Enum.TextXAlignment.Left
fireLabel.Parent = combatFrame

local fireBox = Instance.new("TextBox")
fireBox.Size = UDim2.new(0, 70, 0, 22)
fireBox.Position = UDim2.new(1, -70, 0, 0)
fireBox.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
fireBox.BorderSizePixel = 0
fireBox.Text = "0.05"
fireBox.TextColor3 = Color3.fromRGB(255, 255, 255)
fireBox.Font = Enum.Font.Gotham
fireBox.TextSize = 12
fireBox.ClearTextOnFocus = false
fireBox.Parent = combatFrame
Instance.new("UICorner", fireBox).CornerRadius = UDim.new(0, 4)

local button = Instance.new("TextButton")
button.Size = UDim2.new(1, 0, 0, 35)
button.Position = UDim2.new(0, 0, 0, 30)
button.BackgroundColor3 = Color3.fromRGB(60, 120, 220)
button.BorderSizePixel = 0
button.Text = "Run Script (G)"
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Font = Enum.Font.Gotham
button.TextSize = 14
button.Parent = combatFrame
Instance.new("UICorner", button).CornerRadius = UDim.new(0, 6)

local fireBtn = Instance.new("TextButton")
fireBtn.Size = UDim2.new(1, 0, 0, 40)
fireBtn.Position = UDim2.new(0, 0, 0, 75)
fireBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 100)
fireBtn.BorderSizePixel = 0
fireBtn.Text = "Start Shooting (H)"
fireBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
fireBtn.Font = Enum.Font.GothamBold
fireBtn.TextSize = 14
fireBtn.Parent = combatFrame
Instance.new("UICorner", fireBtn).CornerRadius = UDim.new(0, 6)

local wallBtn = Instance.new("TextButton")
wallBtn.Size = UDim2.new(1, 0, 0, 30)
wallBtn.Position = UDim2.new(0, 0, 0, 125)
wallBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 90)
wallBtn.BorderSizePixel = 0
wallBtn.Text = "Wallbang: OFF"
wallBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
wallBtn.Font = Enum.Font.Gotham
wallBtn.TextSize = 12
wallBtn.Parent = combatFrame
Instance.new("UICorner", wallBtn).CornerRadius = UDim.new(0, 6)

local kickBtn = Instance.new("TextButton")
kickBtn.Size = UDim2.new(1, 0, 0, 30)
kickBtn.Position = UDim2.new(0, 0, 0, 160)
kickBtn.BackgroundColor3 = Color3.fromRGB(60, 180, 100)
kickBtn.BorderSizePixel = 0
kickBtn.Text = "Anti-Kick: ON"
kickBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
kickBtn.Font = Enum.Font.Gotham
kickBtn.TextSize = 12
kickBtn.Parent = combatFrame
Instance.new("UICorner", kickBtn).CornerRadius = UDim.new(0, 6)

-- ================= ФРЕЙМ: PLAYER =================
local playerFrame = Instance.new("Frame")
playerFrame.Size = UDim2.new(1, -30, 0, 200)
playerFrame.Position = UDim2.new(0, 15, 0, 65)
playerFrame.BackgroundTransparency = 1
playerFrame.Visible = false
playerFrame.Parent = box

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(0, 120, 0, 25)
speedLabel.Position = UDim2.new(0, 0, 0, 10)
speedLabel.BackgroundTransparency = 1
speedLabel.Text = "Walk Speed:"
speedLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
speedLabel.Font = Enum.Font.Gotham
speedLabel.TextSize = 14
speedLabel.TextXAlignment = Enum.TextXAlignment.Left
speedLabel.Parent = playerFrame

local speedBox = Instance.new("TextBox")
speedBox.Size = UDim2.new(0, 70, 0, 25)
speedBox.Position = UDim2.new(1, -70, 0, 10)
speedBox.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
speedBox.BorderSizePixel = 0
speedBox.Text = "16"
speedBox.TextColor3 = Color3.fromRGB(255, 255, 255)
speedBox.Font = Enum.Font.Gotham
speedBox.TextSize = 12
speedBox.ClearTextOnFocus = false
speedBox.Parent = playerFrame
Instance.new("UICorner", speedBox).CornerRadius = UDim.new(0, 4)

local jumpLabel = Instance.new("TextLabel")
jumpLabel.Size = UDim2.new(0, 120, 0, 25)
jumpLabel.Position = UDim2.new(0, 0, 0, 50)
jumpLabel.BackgroundTransparency = 1
jumpLabel.Text = "Jump Power:"
jumpLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
jumpLabel.Font = Enum.Font.Gotham
jumpLabel.TextSize = 14
jumpLabel.TextXAlignment = Enum.TextXAlignment.Left
jumpLabel.Parent = playerFrame

local jumpBox = Instance.new("TextBox")
jumpBox.Size = UDim2.new(0, 70, 0, 25)
jumpBox.Position = UDim2.new(1, -70, 0, 50)
jumpBox.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
jumpBox.BorderSizePixel = 0
jumpBox.Text = "50"
jumpBox.TextColor3 = Color3.fromRGB(255, 255, 255)
jumpBox.Font = Enum.Font.Gotham
jumpBox.TextSize = 12
jumpBox.ClearTextOnFocus = false
jumpBox.Parent = playerFrame
Instance.new("UICorner", jumpBox).CornerRadius = UDim.new(0, 4)

local applyBtn = Instance.new("TextButton")
applyBtn.Size = UDim2.new(1, 0, 0, 35)
applyBtn.Position = UDim2.new(0, 0, 0, 90)
applyBtn.BackgroundColor3 = Color3.fromRGB(120, 180, 60)
applyBtn.BorderSizePixel = 0
applyBtn.Text = "Apply Speed & Jump"
applyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
applyBtn.Font = Enum.Font.GothamBold
applyBtn.TextSize = 14
applyBtn.Parent = playerFrame
Instance.new("UICorner", applyBtn).CornerRadius = UDim.new(0, 6)

-- Кнопка Anti-Knockback
local knockBtn = Instance.new("TextButton")
knockBtn.Size = UDim2.new(1, 0, 0, 30)
knockBtn.Position = UDim2.new(0, 0, 0, 140)
knockBtn.BackgroundColor3 = Color3.fromRGB(60, 180, 100)
knockBtn.BorderSizePixel = 0
knockBtn.Text = "Anti-Knockback: ON"
knockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
knockBtn.Font = Enum.Font.Gotham
knockBtn.TextSize = 12
knockBtn.Parent = playerFrame
Instance.new("UICorner", knockBtn).CornerRadius = UDim.new(0, 6)

local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -30, 0, 20)
status.Position = UDim2.new(0, 15, 0, 265)
status.BackgroundTransparency = 1
status.Text = "Ready"
status.TextColor3 = Color3.fromRGB(160, 160, 160)
status.Font = Enum.Font.Gotham
status.TextSize = 12
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = box

-- ================= ЛОГИКА СВОРАЧИВАНИЯ =================
local function updateUIVisibility()
    if isMinimized then
        box.Size = UDim2.new(0, 220, 0, 30)
        title.Text = "Menu (Minimized)"
        tabCombat.Visible = false
        tabPlayer.Visible = false
        combatFrame.Visible = false
        playerFrame.Visible = false
        status.Visible = false
        minimizeBtn.Text = "+"
    else
        box.Size = UDim2.new(0, 220, 0, 290)
        title.Text = "Menu (INSERT to hide)"
        tabCombat.Visible = true
        tabPlayer.Visible = true
        status.Visible = true
        minimizeBtn.Text = "–"
        
        if tabCombat.BackgroundColor3 == Color3.fromRGB(60, 120, 220) then
            combatFrame.Visible = true
            playerFrame.Visible = false
        else
            combatFrame.Visible = false
            playerFrame.Visible = true
        end
    end
end

minimizeBtn.MouseButton1Click:Connect(function()
    isMinimized = not isMinimized
    updateUIVisibility()
end)

tabCombat.MouseButton1Click:Connect(function()
    if isMinimized then return end
    combatFrame.Visible = true
    playerFrame.Visible = false
    tabCombat.BackgroundColor3 = Color3.fromRGB(60, 120, 220)
    tabPlayer.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
end)

tabPlayer.MouseButton1Click:Connect(function()
    if isMinimized then return end
    combatFrame.Visible = false
    playerFrame.Visible = true
    tabCombat.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    tabPlayer.BackgroundColor3 = Color3.fromRGB(60, 120, 220)
end)

-- ================= КЭШ ИНСТРУМЕНТА / REMOTE =================
local cachedTool = nil
local cachedRemote = nil

local function findShootRemote(tool)
    for _, obj in ipairs(tool:GetDescendants()) do
        if obj:IsA("RemoteEvent") then
            local n = obj.Name:lower()
            if n:find("fire") or n:find("shoot") or n:find("click") or n:find("attack") or n:find("mouse") then
                return obj
            end
        end
    end
    return nil
end

local function bindCharacter(char)
    char.ChildAdded:Connect(function(c)
        if c:IsA("Tool") then
            cachedTool = c
            cachedRemote = findShootRemote(c)
        end
    end)
    char.ChildRemoved:Connect(function(c)
        if c == cachedTool then
            cachedTool = nil
            cachedRemote = nil
        end
    end)
    local t = char:FindFirstChildOfClass("Tool")
    if t then
        cachedTool = t
        cachedRemote = findShootRemote(t)
    end
end

if player.Character then bindCharacter(player.Character) end
player.CharacterAdded:Connect(bindCharacter)

-- ================= ХУК =================
local oldNamecall
oldNamecall = hookmetamethod(game, "__namecall", function(self, ...)
    local method = getnamecallmethod()
    
    if not checkcaller() then
        -- Анти-кик
        if antiKickEnabled then
            if method == "Kick" and self:IsA("Player") then
                return
            end
            if method == "FireServer" and typeof(self) == "Instance" then
                local nl = string.lower(self.Name)
                if string.find(nl, "kick") or string.find(nl, "ban") or string.find(nl, "anticheat") or string.find(nl, "detect") then
                    return
                end
            end
        end

        -- Анти-откидывание (Anti-Knockback)
        if antiKnockbackEnabled then
            -- Блокируем изменение состояния на Ragdoll / Physics
            if method == "ChangeState" and self:IsA("Humanoid") then
                local state = ...
                if state == Enum.HumanoidStateType.Physics or state == Enum.HumanoidStateType.Ragdoll then
                    return
                end
            end
            -- Блокируем физические импульсы (взрывы, выстрелы)
            if (method == "ApplyImpulse" or method == "ApplyImpulseAtPosition") and self:IsA("BasePart") then
                if self:IsDescendantOf(player.Character) then
                    return
                end
            end
        end

        -- Валлбенг
        if wallbangEnabled and method == "FireServer" and self == cachedRemote then
            local args = table.pack(...)
            local char = player.Character
            if char then
                local head = char:FindFirstChild("Head")
                if head then
                    for i = 1, args.n do
                        local v = args[i]
                        local t = typeof(v)
                        if t == "Vector3" then
                            local dir = v - head.Position
                            if dir.Magnitude > 0.1 then
                                args[i] = head.Position + dir.Unit * 500
                            end
                        elseif t == "CFrame" then
                            args[i] = v * CFrame.new(0, 0, -500)
                        end
                    end
                end
            end
            return oldNamecall(self, table.unpack(args, 1, args.n))
        end
    end

    return oldNamecall(self, ...)
end)

-- ================= МОНИТОРИНГ ANTI-KNOCKBACK =================
RunService.Heartbeat:Connect(function()
    if not antiKnockbackEnabled then return end
    local char = player.Character
    if not char then return end
    
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        -- Сбрасываем состояние "лежания" и "сидения"
        if hum.PlatformStand then hum.PlatformStand = false end
        if hum.Sit and hum.WalkSpeed > 0 then hum.Sit = false end
    end
    
    -- Удаляем BodyVelocity/Force, которые игра добавляет для откидывания
    for _, v in ipairs(char:GetDescendants()) do
        if v:IsA("BodyVelocity") or v:IsA("BodyForce") or v:IsA("BodyThrust") or v:IsA("BodyAngularVelocity") then
            v:Destroy()
        end
    end
end)

-- ================= ФУНКЦИЯ СКОРОСТИ И ПРЫЖКА =================
local function applyMovement()
    local char = player.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        local speed = tonumber(speedBox.Text) or 16
        local jump = tonumber(jumpBox.Text) or 50
        
        hum.WalkSpeed = speed
        if hum.UseJumpPower then
            hum.JumpPower = jump
        else
            hum.JumpHeight = jump
        end
        status.Text = "Speed/Jump applied!"
    end
end

applyBtn.MouseButton1Click:Connect(applyMovement)

player.CharacterAdded:Connect(function(char)
    task.wait(1)
    applyMovement()
end)

-- ================= RUN SCRIPT =================
local rateKeys = {"FireRate", "FireDelay", "ShootDelay", "ShootCooldown", "Cooldown", "Delay", "Rate", "ReloadTime", "ReloadDelay"}

local function scanGC(fireRate)
    local count = 0
    for _, v in pairs(getgc(true)) do
        if type(v) == "table" then
            if rawget(v, "Mag") ~= nil and v.Mag ~= math.huge then
                v.Mag = math.huge
            end
            for i = 1, #rateKeys do
                local val = rawget(v, rateKeys[i])
                if type(val) == "number" then
                    v[rateKeys[i]] = fireRate
                end
            end
        end
        count += 1
        if count % 5000 == 0 then task.wait() end
    end
end

local function runScript()
    local fireRate = tonumber(fireBox.Text) or 0.05
    if fireRate <= 0 then fireRate = 0.05 end
    scanGC(fireRate)
end

local running = false
local function triggerScript()
    if running then return end
    running = true
    local ok, err = pcall(runScript)
    button.Text = ok and "Done!" or "Error"
    if not ok then warn(err) end
    task.wait(1.5)
    button.Text = "Run Script (G)"
    running = false
end

button.MouseButton1Click:Connect(triggerScript)

-- ================= AUTO SHOOT =================
local firing = false
local fireConn = nil
local nextShotTime = 0

local function doShoot()
    local tool = cachedTool
    if not tool then return end
    pcall(function() tool:Activate() end)
end

local function startFire()
    firing = true
    fireBtn.Text = "Stop Shooting (H)"
    fireBtn.BackgroundColor3 = Color3.fromRGB(220, 70, 70)
    nextShotTime = 0
    
    fireConn = RunService.Heartbeat:Connect(function()
        if not firing then return end
        local rate = tonumber(fireBox.Text) or 0.05
        if rate < 0.016 then rate = 0.016 end
        
        if os.clock() >= nextShotTime then
            doShoot()
            nextShotTime = os.clock() + rate
        end
    end)
    status.Text = "Shooting…"
end

local function stopFire()
    firing = false
    if fireConn then fireConn:Disconnect(); fireConn = nil end
    fireBtn.Text = "Start Shooting (H)"
    fireBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 100)
    status.Text = "Idle"
end

fireBtn.MouseButton1Click:Connect(function()
    if firing then stopFire() else startFire() end
end)

-- ================= TOGGLES =================
wallBtn.MouseButton1Click:Connect(function()
    wallbangEnabled = not wallbangEnabled
    wallBtn.Text = wallbangEnabled and "Wallbang: ON" or "Wallbang: OFF"
    wallBtn.BackgroundColor3 = wallbangEnabled and Color3.fromRGB(220, 140, 60) or Color3.fromRGB(80, 80, 90)
end)

kickBtn.MouseButton1Click:Connect(function()
    antiKickEnabled = not antiKickEnabled
    kickBtn.Text = antiKickEnabled and "Anti-Kick: ON" or "Anti-Kick: OFF"
    kickBtn.BackgroundColor3 = antiKickEnabled and Color3.fromRGB(60, 180, 100) or Color3.fromRGB(120, 60, 60)
end)

knockBtn.MouseButton1Click:Connect(function()
    antiKnockbackEnabled = not antiKnockbackEnabled
    knockBtn.Text = antiKnockbackEnabled and "Anti-Knockback: ON" or "Anti-Knockback: OFF"
    knockBtn.BackgroundColor3 = antiKnockbackEnabled and Color3.fromRGB(60, 180, 100) or Color3.fromRGB(120, 60, 60)
end)

-- ================= ХОТКЕИ =================
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.Insert then
        box.Visible = not box.Visible
    elseif input.KeyCode == Enum.KeyCode.G then
        triggerScript()
    elseif input.KeyCode == Enum.KeyCode.H then
        if firing then stopFire() else startFire() end
    end
end)