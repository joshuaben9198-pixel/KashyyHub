--[[
    Kashyy Hub - Universe Football
    Menu: Right Shift / K button (PC), D-Pad Left or Select (controller). Fully usable with a controller.
    Every feature toggle has a key chip: click it, press a key or controller button (Esc clears). Configs tab: save / load / delete settings, plus auto-load on start.
    Re-running the script unloads the old copy first, so you never get doubles.
]]

-------------------------------------------------
-- SERVICES
-------------------------------------------------
local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local GuiService = game:GetService("GuiService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-------------------------------------------------
-- SINGLE INSTANCE + CLEAN UNLOAD
-------------------------------------------------
local env = (getgenv and getgenv()) or _G
if env.KashyyHubUnload then
    pcall(env.KashyyHubUnload)
end

local conns = {}
local alive = true
local function track(connection)
    table.insert(conns, connection)
    return connection
end

-- runs a loop body safely: one warning at most, never spams or breaks other features
local errored = {}
local function guarded(name, fn)
    return function(a, b, c)
        local ok, err = pcall(fn, a, b, c)
        if not ok and not errored[name] then
            errored[name] = true
            warn("[Kashyy Hub] " .. name .. " error: " .. tostring(err))
        end
    end
end

-------------------------------------------------
-- SETTINGS
-------------------------------------------------
-- Ball TP: eases the football into your hand when it is close
local BALLTP_ENABLED = false
local ballTpReach = 20       -- studs (fixed)
local ballTpStrength = 60    -- 1 - 100 (fixed)

-- Ball hitbox: a box around the football; any part of you inside it counts as touching the ball
local HITBOX_ENABLED = false
local hitboxSize = 10        -- studs (edge of the catch box)
local HITBOX_SHOW = true     -- draw the box around the ball

-- Ball manipulation: faster, flatter throws for balls you throw
local BALLMOD_ENABLED = false
local throwBoost = 1.4       -- 1 - 3 (speed multiplier at release)
local ballFloat = 40         -- 0 - 100 (% of gravity cancelled in flight)

-- Gravity: how heavy YOU are (the ball and other players are not affected)
local GRAVITY_ENABLED = false
local gravityPct = 55        -- % of normal gravity (lower = floaty, higher = heavy)

-- Arm extender: your hands grow (invisibly) while you hold click, so catches register from far away
local ARM_ENABLED = false
local armReach = 20          -- how far away the ball can be and still be pulled to your hand (studs)
local ARM_NEED_CLICK = false -- off: works by itself inside Max Reach; on: only while you hold click / R2

-- Boost: launches you upward when you are airborne on top of another player
local BOOST_ENABLED = false
local boostStrength = 0      -- 0 - 50

-- Dive boost: raises the game's DivePower value
local DIVE_ENABLED = false
local diveStrength = 0       -- 0 - 50

-- Vector pull (same defaults/limits as the original script)
local PULL_ENABLED = true
local PULL_ALWAYS = false    -- pull without holding anything
local PULL_CLICK = true      -- hold left mouse / R2 to pull
local PULL_AIR = true        -- only when the ball is airborne
local magnetSmoothness = 0.15
local pullRadius = 100
local snapSpeed = 1.0
local pullLead = 12          -- how far ahead of the ball it aims

local MIN_SMOOTHNESS, MAX_SMOOTHNESS = 0.001, 3
local MIN_RADIUS, MAX_RADIUS = 5, 500
local MIN_SNAP, MAX_SNAP = 0.001, 15

-- Auto sticky (jump onto a player's head and ride it)
local STICKY_ENABLED = false
local stickyPull = 50          -- 0 - 100
local stickyStickiness = 100   -- 0 - 100

-- Loop speed
local SPEED_ENABLED = false
local loopSpeed = 30
local CFRAME_SPEED = false
local DEFAULT_SPEED = 16

-- Interface / utility
local NOTIFY_ENABLED = true
local SHOW_FPS = true
local ANTIAFK_ENABLED = true
local uiScale = 1

-- Misc
local FPS_BOOSTED = false
local HUD_ENABLED = true

-------------------------------------------------
-- THEME (accent colour is switchable in Settings)
-------------------------------------------------
local C = {
    bg     = Color3.fromRGB(8, 8, 8),
    panel  = Color3.fromRGB(14, 14, 14),
    row    = Color3.fromRGB(21, 21, 21),
    hover  = Color3.fromRGB(34, 34, 34),
    stroke = Color3.fromRGB(52, 52, 52),
    text   = Color3.fromRGB(245, 245, 245),
    sub    = Color3.fromRGB(150, 150, 150),
    off    = Color3.fromRGB(58, 58, 58),
    good   = Color3.fromRGB(255, 255, 255),
    bad    = Color3.fromRGB(120, 120, 120),
    warn   = Color3.fromRGB(190, 190, 190),
}
local BLACK = Color3.fromRGB(0, 0, 0)
local HOVER_TWEEN = TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

local accent = Color3.fromRGB(255, 255, 255)
local accentHooks = {}

-- registers a function that is called now and every time the accent changes
local function onAccent(fn)
    table.insert(accentHooks, fn)
    pcall(fn, accent)
end

local function paint(inst, prop)
    onAccent(function(c) inst[prop] = c end)
end

-------------------------------------------------
-- OVERLAY: toasts + HUD + mobile open button live here
-------------------------------------------------
local overlayGui = Instance.new("ScreenGui")
overlayGui.Name = "Kashyy Hub Overlay"
overlayGui.ResetOnSpawn = false
overlayGui.IgnoreGuiInset = true
overlayGui.DisplayOrder = 60
overlayGui.Parent = PlayerGui

local toastHolder = Instance.new("Frame")
toastHolder.AnchorPoint = Vector2.new(1, 0)
toastHolder.Position = UDim2.new(1, -16, 0, 16)
toastHolder.Size = UDim2.new(0, 250, 0, 300)
toastHolder.BackgroundTransparency = 1
toastHolder.Parent = overlayGui
local toastLayout = Instance.new("UIListLayout", toastHolder)
toastLayout.Padding = UDim.new(0, 6)
toastLayout.SortOrder = Enum.SortOrder.LayoutOrder

local toastCount = 0
local function toast(text, kind)
    if not NOTIFY_ENABLED or not alive then return end
    toastCount = toastCount + 1

    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 34)
    f.BackgroundColor3 = C.panel
    f.BackgroundTransparency = 1
    f.BorderSizePixel = 0
    f.LayoutOrder = toastCount
    f.Parent = toastHolder
    Instance.new("UICorner", f).CornerRadius = UDim.new(0, 8)
    local st = Instance.new("UIStroke", f)
    st.Color = C.stroke
    st.Thickness = 1
    st.Transparency = 1

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(0, 3, 1, -12)
    bar.Position = UDim2.fromOffset(8, 6)
    bar.BorderSizePixel = 0
    bar.BackgroundTransparency = 1
    bar.BackgroundColor3 = (kind == "good" and C.good) or (kind == "bad" and C.bad)
        or (kind == "warn" and C.warn) or accent
    bar.Parent = f
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local lab = Instance.new("TextLabel")
    lab.Position = UDim2.fromOffset(20, 0)
    lab.Size = UDim2.new(1, -28, 1, 0)
    lab.BackgroundTransparency = 1
    lab.Text = text
    lab.TextColor3 = C.text
    lab.TextTransparency = 1
    lab.Font = Enum.Font.GothamMedium
    lab.TextSize = 13
    lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.TextTruncate = Enum.TextTruncate.AtEnd
    lab.Parent = f

    local fin = TweenInfo.new(0.18)
    TweenService:Create(f, fin, {BackgroundTransparency = 0.05}):Play()
    TweenService:Create(st, fin, {Transparency = 0}):Play()
    TweenService:Create(bar, fin, {BackgroundTransparency = 0}):Play()
    TweenService:Create(lab, fin, {TextTransparency = 0}):Play()

    -- keep at most 5 on screen
    local kids = {}
    for _, ch in ipairs(toastHolder:GetChildren()) do
        if ch:IsA("Frame") then table.insert(kids, ch) end
    end
    if #kids > 5 then kids[1]:Destroy() end

    task.delay(2.2, function()
        if not f.Parent then return end
        local fout = TweenInfo.new(0.25)
        TweenService:Create(f, fout, {BackgroundTransparency = 1}):Play()
        TweenService:Create(st, fout, {Transparency = 1}):Play()
        TweenService:Create(bar, fout, {BackgroundTransparency = 1}):Play()
        TweenService:Create(lab, fout, {TextTransparency = 1}):Play()
        task.wait(0.28)
        if f.Parent then f:Destroy() end
    end)
end

-- HUD (always visible, even with the menu closed)
local HUD = {fps = 60}
do
    local f = Instance.new("Frame")
    f.Position = UDim2.fromOffset(12, 12)
    f.Size = UDim2.fromOffset(0, 0)
    f.AutomaticSize = Enum.AutomaticSize.XY
    f.BackgroundColor3 = C.bg
    f.BackgroundTransparency = 0.2
    f.BorderSizePixel = 0
    f.Visible = false
    f.Parent = overlayGui
    Instance.new("UICorner", f).CornerRadius = UDim.new(0, 8)
    local st = Instance.new("UIStroke", f)
    st.Color = C.stroke
    st.Thickness = 1
    local pad = Instance.new("UIPadding", f)
    pad.PaddingLeft = UDim.new(0, 10)
    pad.PaddingRight = UDim.new(0, 10)
    pad.PaddingTop = UDim.new(0, 7)
    pad.PaddingBottom = UDim.new(0, 7)
    local lay = Instance.new("UIListLayout", f)
    lay.Padding = UDim.new(0, 2)
    lay.SortOrder = Enum.SortOrder.LayoutOrder

    local function mk(order, size, font)
        local t = Instance.new("TextLabel")
        t.Size = UDim2.fromOffset(0, 0)
        t.AutomaticSize = Enum.AutomaticSize.XY
        t.BackgroundTransparency = 1
        t.TextColor3 = C.text
        t.Font = font
        t.TextSize = size
        t.RichText = true
        t.TextXAlignment = Enum.TextXAlignment.Left
        t.LayoutOrder = order
        t.Parent = f
        return t
    end

    HUD.frame = f
    HUD.title = mk(1, 13, Enum.Font.GothamBold)
    HUD.title.Text = "Kashyy Hub"
    paint(HUD.title, "TextColor3")
    HUD.sub = mk(2, 11, Enum.Font.Gotham)
    HUD.sub.TextColor3 = C.sub
    HUD.lines = mk(3, 12, Enum.Font.GothamMedium)
end

-------------------------------------------------
-- HELPERS
-------------------------------------------------
local function getHRP()
    local char = LocalPlayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid()
    local char = LocalPlayer.Character
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function flat(v)
    return Vector3.new(v.X, 0, v.Z)
end

local function fireTouch(part, ball)
    if not firetouchinterest then return end
    pcall(function()
        firetouchinterest(part, ball, 0)
        firetouchinterest(part, ball, 1)
    end)
end

local function boostSimRadius()
    pcall(function()
        if setsimulationradius then
            setsimulationradius(1e6, 1e6)
        elseif sethiddenproperty then
            sethiddenproperty(LocalPlayer, "SimulationRadius", 1e6)
        end
    end)
end

-------------------------------------------------
-- BALL FINDER (automatic, runs in the background)
-- 1) looks for football / pigskin / ball names that are small and loose
-- 2) skips decorations (disco balls etc.) and anything you told it to ignore
-- 3) you can click the real ball (Ball tab > Pick Ball) to lock onto it
-------------------------------------------------
local cachedBall = nil
local heldBallCached = nil    -- a football in ANOTHER player's hands (Ball TP can snatch it)

local CATCH_PARTS = {
    "RightHand", "LeftHand", "RightLowerArm", "LeftLowerArm", "Right Arm", "Left Arm",
    "RightUpperArm", "LeftUpperArm", "HumanoidRootPart", "UpperTorso", "LowerTorso", "Torso", "Head",
}

-- names that contain "ball"/"football" but are decorations, gear or other sports, never the ball
local BAD_WORDS = {
    "disco", "mirror", "party", "light", "lamp", "lantern", "confetti", "glitter", "decor",
    "ornament", "beach", "bowling", "basket", "tennis", "golf", "field", "goal", "stand",
    "helmet", "jersey", "cleat", "glove", "hat", "pad", "shirt", "pants",
}

-- true when the part sits inside a character (someone is holding it)
local function isHeld(obj)
    local model = obj:FindFirstAncestorOfClass("Model")
    return model ~= nil and model:FindFirstChildOfClass("Humanoid") ~= nil
end

local function hasBadWord(n)
    for _, w in ipairs(BAD_WORDS) do
        if n:find(w, 1, true) then return true end
    end
    return false
end

-- 1 = football / pigskin, 2 = plain "ball", nil = not a ball
local function nameScore(n)
    if hasBadWord(n) or n:find("baseball", 1, true) then return nil end
    if n:find("football", 1, true) or n:find("pigskin", 1, true) then return 1 end
    if n:find("ball", 1, true) then return 2 end
    return nil
end

-- a real ball is small and loose (a clearly named football may be anchored, e.g. on a tee)
local function plausible(obj, score)
    local sz = obj.Size
    local m = math.max(sz.X, sz.Y, sz.Z)
    if m > 6 or m < 0.4 then return false end
    if obj.Anchored and score ~= 1 then return false end
    return true
end

-- a part called "Handle" inside a Tool/Model called Football
local function toolBallHandle(obj)
    if obj.Name:lower() ~= "handle" then return false end
    local par = obj.Parent
    if not par or not (par:IsA("Tool") or par:IsA("Model")) then return false end
    local pn = par.Name:lower()
    return not hasBadWord(pn) and (pn:find("football", 1, true) ~= nil or pn:find("pigskin", 1, true) ~= nil)
end

-- score for a loose part, or nil when it is not a usable ball
local function ballScore(obj)
    if not obj:IsA("BasePart") then return nil end
    local score = nameScore(obj.Name:lower())
    if not score and toolBallHandle(obj) then score = 1 end
    if not score or isHeld(obj) or not plausible(obj, score) then return nil end
    return score
end

-- the football inside another player's character (exact names only, so helmets never match)
local heldCache = setmetatable({}, {__mode = "k"})   -- character -> {part, t}
local function heldBallOf(char)
    local c = heldCache[char]
    local now = os.clock()
    if c and c.part and c.part.Parent and c.part:IsDescendantOf(char) then return c.part end
    if c and now - c.t < 1.5 then return nil end
    local found = nil
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BasePart") then
            local n = d.Name:lower()
            if n == "football" or n == "footballmain" or n == "pigskin" or toolBallHandle(d) then
                found = d
                break
            end
        end
    end
    heldCache[char] = {part = found, t = now}
    return found
end

local function nearestHeldBall(origin)
    if not origin then return nil end
    local best, bestD = nil, 60
    for _, plr in ipairs(Players:GetPlayers()) do
        local ch = plr ~= LocalPlayer and plr.Character
        local root = ch and ch:FindFirstChild("HumanoidRootPart")
        if root and (root.Position - origin).Magnitude < 70 then
            local b = heldBallOf(ch)
            if b then
                local d = (b.Position - origin).Magnitude
                if d < bestD then best, bestD = b, d end
            end
        end
    end
    return best
end

local function newPicker(origin)
    local best, bestScore, bestDist = nil, 99, math.huge
    local function consider(obj)
        local score = ballScore(obj)
        if not score then return end
        local d = origin and (obj.Position - origin).Magnitude or 0
        if score < bestScore or (score == bestScore and d < bestDist) then
            best, bestScore, bestDist = obj, score, d
        end
    end
    return consider, function() return best, bestScore end
end

local function shallowScan(origin)
    local consider, result = newPicker(origin)
    local function scan(parent, depth)
        for _, child in ipairs(parent:GetChildren()) do
            consider(child)
            if depth > 0 and (child:IsA("Model") or child:IsA("Tool") or child:IsA("Folder"))
                and not child:FindFirstChildOfClass("Humanoid") then
                scan(child, depth - 1)
            end
        end
    end
    scan(Workspace, 2)
    return result()
end

-- full-map scan, yields every few hundred parts so it never causes a hitch
local function deepScan(origin)
    local consider, result = newPicker(origin)
    for i, obj in ipairs(Workspace:GetDescendants()) do
        if i % 500 == 0 then task.wait() end
        if obj.Parent then consider(obj) end
    end
    return (result())
end

task.spawn(function()
    local lastDeep = 0
    while alive do
        pcall(function()
            local hrp = getHRP()
            local origin = hrp and hrp.Position

            if cachedBall and (not cachedBall.Parent or not ballScore(cachedBall)) then
                cachedBall = nil
            end

            local found, foundScore = shallowScan(origin)
            if found then
                -- keep the current ball unless the new one is a clearly better match
                local keep = cachedBall and cachedBall ~= found and (ballScore(cachedBall) or 99) <= foundScore
                if not keep then cachedBall = found end
            elseif not cachedBall and not heldBallCached and os.clock() - lastDeep > 8 then
                lastDeep = os.clock()
                cachedBall = deepScan(origin)
            end

            heldBallCached = nearestHeldBall(origin)
        end)
        task.wait(0.3)
    end
end)

local function getFootball()
    if cachedBall and cachedBall.Parent then return cachedBall end
    return nil
end

-- the closest football: loose on the field, or in another player's hands
local function getAnyBall()
    local loose = cachedBall and cachedBall.Parent and cachedBall or nil
    local held = heldBallCached and heldBallCached.Parent and heldBallCached or nil
    if loose and held then
        local hrp = getHRP()
        if hrp and (held.Position - hrp.Position).Magnitude < (loose.Position - hrp.Position).Magnitude then
            return held
        end
        return loose
    end
    return loose or held
end

local raycastParams = RaycastParams.new()
raycastParams.FilterType = Enum.RaycastFilterType.Exclude

local function isBallInAir(ball)
    if not ball then return false end
    if ball.AssemblyLinearVelocity.Magnitude <= 8 then return false end

    local char = LocalPlayer.Character
    raycastParams.FilterDescendantsInstances = {ball, char}
    local rayResult = Workspace:Raycast(ball.Position, Vector3.new(0, -4, 0), raycastParams)
    return rayResult == nil
end

-- registers a touch from every catch part we have
local function touchBall(ball)
    local char = LocalPlayer.Character
    if not char then return end
    for _, name in ipairs(CATCH_PARTS) do
        local part = char:FindFirstChild(name)
        if part and part:IsA("BasePart") then
            fireTouch(part, ball)
        end
    end
end

-------------------------------------------------
-- FPS BOOST
-------------------------------------------------
local function fpsBoost()
    if FPS_BOOSTED then toast("FPS Boost already on") return end
    FPS_BOOSTED = true

    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    pcall(function() Lighting.GlobalShadows = false end)
    pcall(function() Lighting.FogEnd = 9e9 end)

    for _, v in ipairs(Lighting:GetDescendants()) do
        if v:IsA("PostEffect") or v:IsA("Atmosphere") or v:IsA("Clouds") then
            pcall(function() v.Enabled = false end)
        end
    end

    local function optimize(v)
        if v == cachedBall then return end
        if v:IsA("BasePart") then
            v.Material = Enum.Material.SmoothPlastic
            v.Reflectance = 0
            v.CastShadow = false
        elseif v:IsA("Decal") or v:IsA("Texture") then
            v.Transparency = 1
        elseif v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Smoke")
            or v:IsA("Fire") or v:IsA("Sparkles") or v:IsA("Beam") then
            v.Enabled = false
        end
    end

    task.spawn(function()
        local count = 0
        for _, v in ipairs(Workspace:GetDescendants()) do
            pcall(optimize, v)
            count = count + 1
            if count % 400 == 0 then task.wait() end
        end
    end)
    track(Workspace.DescendantAdded:Connect(function(v) pcall(optimize, v) end))
    toast("FPS Boost applied")
end

-------------------------------------------------
-- LOOP SPEED
-- WalkSpeed mode: the speed is re-applied the instant the game changes it (and every frame),
-- so it never flickers back. The game's own speed is remembered and put back when you turn
-- it off or change mode. CFrame mode: adds movement on top of walking, skipped while seated.
-------------------------------------------------
local speedBase, speedHum, speedConn = nil, nil, nil

local function applySpeed()
    if not SPEED_ENABLED or CFRAME_SPEED then return end
    local hum = getHumanoid()
    if not hum then return end

    if hum ~= speedHum then
        -- new character: hook its WalkSpeed so a game-side reset is undone straight away
        if speedConn then speedConn:Disconnect() speedConn = nil end
        speedHum, speedBase = hum, nil
        speedConn = hum:GetPropertyChangedSignal("WalkSpeed"):Connect(function()
            if SPEED_ENABLED and not CFRAME_SPEED and hum.WalkSpeed ~= loopSpeed then
                hum.WalkSpeed = loopSpeed
            end
        end)
        track(speedConn)
    end

    if speedBase == nil and hum.WalkSpeed ~= loopSpeed then speedBase = hum.WalkSpeed end
    if hum.WalkSpeed ~= loopSpeed then hum.WalkSpeed = loopSpeed end
end

local function resetSpeed()
    if speedConn then speedConn:Disconnect() speedConn = nil end
    local hum = getHumanoid()
    if hum and speedBase then hum.WalkSpeed = speedBase end
    speedBase, speedHum = nil, nil
end

track(RunService.Stepped:Connect(guarded("speedA", applySpeed)))
track(RunService.Heartbeat:Connect(guarded("speedB", applySpeed)))
track(RunService.RenderStepped:Connect(guarded("speedC", applySpeed)))

track(RunService.Heartbeat:Connect(guarded("speedCf", function(dt)
    if not (SPEED_ENABLED and CFRAME_SPEED) then return end
    local hum, hrp = getHumanoid(), getHRP()
    if not hum or not hrp or hum.Health <= 0 or hum.Sit then return end
    local dir = hum.MoveDirection
    if dir.Magnitude > 0.05 then
        hrp.CFrame = hrp.CFrame + dir * (loopSpeed * math.min(dt, 0.05))
    end
end)))

-------------------------------------------------
-- PULL VECTOR: pulls YOU to the ball
-------------------------------------------------
local clickDown = false     -- left mouse / R2
local Vector3Zero = Vector3.zero
local UpVectorOffset = Vector3.new(0, 0.2, 0)

track(RunService.RenderStepped:Connect(guarded("pull", function(dt)
    if not PULL_ENABLED then return end
    if not (PULL_ALWAYS or (PULL_CLICK and clickDown)) then return end

    local hrp = getHRP()
    local ball = getFootball()
    if not hrp or not ball then return end

    local ballPos = ball.Position
    local hrpPos = hrp.Position

    if (ballPos - hrpPos).Magnitude > pullRadius then return end
    if PULL_AIR and not isBallInAir(ball) then return end

    local velocity = ball.AssemblyLinearVelocity
    local predict = (velocity.Magnitude > 0) and (velocity.Unit * (pullLead + snapSpeed * 1.5)) or Vector3Zero
    local targetPos = ballPos + predict + UpVectorOffset

    if (targetPos - hrpPos).Magnitude < 0.4 then return end

    local power = math.clamp(snapSpeed, MIN_SNAP, MAX_SNAP)
    local smooth = math.clamp(magnetSmoothness, MIN_SMOOTHNESS, MAX_SMOOTHNESS)

    local strength = (power * 18) * (0.35 + smooth)
    local alpha = 1 - math.exp(-strength * dt)
    alpha = math.clamp(alpha, 0.002, 0.9)

    local newPos = hrpPos:Lerp(targetPos, alpha)
    hrp.CFrame = CFrame.new(newPos) * (hrp.CFrame - hrp.CFrame.Position)
end)))

-------------------------------------------------
-- FEATURE HOOKS (shared with the menu below)
-------------------------------------------------
local FX = {}
-- safe stubs so the menu still loads even if a feature block fails
FX.resetArm = function() end
FX.resetBoost = function() end
FX.unhook = function() end
FX.updateDive = function() end
FX.resetDive = function() end
FX.stickyLocked = function() return false end
FX.resetBallTp = function() end
FX.resetHitbox = function() end
FX.resetGravity = function() end
FX.stickyOn = function() end

-- runs a feature block; if it errors, the rest of the hub still loads and you get a warning
local function section(name, fn)
    local ok, err = pcall(fn)
    if not ok then
        warn("[Kashyy Hub] section '" .. name .. "' failed to load: " .. tostring(err))
    end
end

-------------------------------------------------
-- BALL CONTROL (Ball TP + Arm Extender + Catch Box)
-- Only things that REPLICATE count on the server: your position, and the ball's position while you
-- own it. So all three features work the way Ball TP does, by moving the ball to your hand.
--   Ball TP       a ball inside Reach is eased to your hand (gentle, curves in)
--   Arm Extender  the ball inside Max Reach is pulled to your hand fast (optionally only while you hold click)
--   Catch Box     any part of you inside the box around the ball: it is pulled to your hand fast
-- A ball in another player's hands is only reached for (touch events), never dragged.
-------------------------------------------------
section("ballTp", function()
    local GROUP = "BallTPPull"
    local PhysicsService = game:GetService("PhysicsService")
    local groupReady = false

    -- a collision group that doesn't collide with the map or itself, so the ball glides to you
    local function ensureGroup()
        if groupReady then return true end
        local ok = pcall(function()
            if not PhysicsService:IsCollisionGroupRegistered(GROUP) then
                PhysicsService:RegisterCollisionGroup(GROUP)
            end
            PhysicsService:CollisionGroupSetCollidable(GROUP, "Default", false)
            PhysicsService:CollisionGroupSetCollidable(GROUP, GROUP, false)
        end)
        groupReady = ok
        return ok
    end

    local prepared, saved = nil, nil

    local function restore()
        if prepared and saved then
            pcall(function()
                if prepared.Parent then
                    prepared.CanCollide = saved.canCollide
                    prepared.CollisionGroup = saved.group
                end
            end)
        end
        prepared, saved = nil, nil
    end
    function FX.resetBallTp() restore() end

    -- one-time setup per ball
    local function prepare(ball)
        if prepared == ball then return end
        restore()
        prepared = ball
        saved = {canCollide = ball.CanCollide, group = ball.CollisionGroup}
        boostSimRadius()
        pcall(function() ball:SetNetworkOwner(LocalPlayer) end)
        pcall(function()
            ball.Anchored = false
            ball.Massless = false
        end)
        if ensureGroup() then
            pcall(function() ball.CollisionGroup = GROUP end)
        end
        pcall(function() ball.CanCollide = false end)
    end

    -- is any part of you inside the catch box around the ball?
    local function boxHasYou(char, ball)
        local half = math.clamp(hitboxSize, 2, 60) / 2
        for _, name in ipairs(CATCH_PARTS) do
            local p = char:FindFirstChild(name)
            if p and p:IsA("BasePart") then
                local rel = p.Position - ball.Position
                local reach = half + math.max(p.Size.X, p.Size.Y, p.Size.Z) / 2
                if math.abs(rel.X) <= reach and math.abs(rel.Y) <= reach and math.abs(rel.Z) <= reach then
                    return true
                end
            end
        end
        return false
    end

    local lastTouch = 0
    track(RunService.Heartbeat:Connect(guarded("ballTp", function(dt)
        if not (BALLTP_ENABLED or HITBOX_ENABLED or ARM_ENABLED) then
            if prepared then restore() end
            return
        end

        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum or hum.Health <= 0 then return end

        local ball = getAnyBall()
        if not ball or ball:IsDescendantOf(char) then
            if prepared then restore() end
            return
        end

        -- aim point: your right hand
        local hand = char:FindFirstChild("RightHand") or char:FindFirstChild("Right Arm")
        local target = hand and (hand.Position + hrp.CFrame.LookVector * 0.5)
            or (hrp.Position + hrp.CFrame.LookVector * 1.3 + Vector3.new(0, 1.1, 0))
        local toTarget = target - ball.Position
        local d = toTarget.Magnitude

        -- who is asking for the ball?
        local snap = (ARM_ENABLED and (clickDown or not ARM_NEED_CLICK) and d <= armReach)
            or (HITBOX_ENABLED and boxHasYou(char, ball))
        local ease = BALLTP_ENABLED and d <= ballTpReach
        if not snap and not ease then
            if prepared == ball then restore() end
            return
        end

        local now = os.clock()
        local function touch()
            if now - lastTouch >= 0.05 then
                lastTouch = now
                touchBall(ball)
            end
        end

        -- in another player's hands: just reach for it, never drag it
        if isHeld(ball) then
            if prepared then restore() end
            touch()
            return
        end

        prepare(ball)
        if d < 0.05 then return end

        -- the last few studs: put the ball right in your hand so the catch always registers
        if d <= 3.5 then
            ball.CFrame = CFrame.new(target) * (ball.CFrame - ball.CFrame.Position)
            ball.AssemblyLinearVelocity = Vector3.zero
            touch()
            return
        end

        if snap then
            -- Arm Extender / Catch Box: straight at your hand, fast
            ball.AssemblyLinearVelocity = (toTarget / d) * math.clamp(60 + d * 20, 60, 220)
            ball.AssemblyAngularVelocity = Vector3.zero
            if d <= 12 then touch() end
            return
        end

        -- Ball TP: gentle, curves in instead of homing
        local strength = math.clamp(ballTpStrength, 1, 100) / 100
        local speed = math.clamp(10 + d * 12, 12, 70) * (0.35 + 1.1 * strength)
        local desired = (toTarget / d) * speed
        desired = Vector3.new(desired.X, math.clamp(desired.Y, -12, 12), desired.Z)
        local alpha = math.clamp(dt * (8 + 16 * strength), 0.05, 0.5)
        ball.AssemblyLinearVelocity = ball.AssemblyLinearVelocity:Lerp(desired, alpha)
        ball.AssemblyAngularVelocity = ball.AssemblyAngularVelocity * 0.8
        if d <= 8 then touch() end
    end)))
end)

-------------------------------------------------
-- BALL HITBOX (catch box): draws the box around the loose football.
-- The catching itself happens in Ball Control above (a part of you inside the box pulls the ball in).
-------------------------------------------------
section("ballHitbox", function()
    local boxPart, selBox = nil, nil

    local function destroyBox()
        if selBox then pcall(function() selBox:Destroy() end) selBox = nil end
        if boxPart then pcall(function() boxPart:Destroy() end) boxPart = nil end
    end
    function FX.resetHitbox() destroyBox() end

    local function ensureBox()
        if boxPart and boxPart.Parent then return end
        destroyBox()
        boxPart = Instance.new("Part")
        boxPart.Name = "KashyyCatchBox"
        boxPart.Anchored = true
        boxPart.CanCollide = false
        boxPart.CanQuery = false
        boxPart.CanTouch = false
        boxPart.CastShadow = false
        boxPart.Transparency = 1
        boxPart.Parent = Workspace.CurrentCamera or Workspace

        selBox = Instance.new("SelectionBox")
        selBox.Adornee = boxPart
        selBox.Color3 = Color3.fromRGB(255, 255, 255)
        selBox.SurfaceColor3 = Color3.fromRGB(255, 255, 255)
        selBox.LineThickness = 0.04
        selBox.Parent = boxPart
    end

    local function showBox(on)
        if not selBox then return end
        selBox.Transparency = on and 0 or 1
        selBox.SurfaceTransparency = on and 0.93 or 1
    end

    track(RunService.RenderStepped:Connect(guarded("ballHitbox", function()
        if not HITBOX_ENABLED then
            if boxPart then destroyBox() end
            return
        end

        local char = LocalPlayer.Character
        local ball = getFootball()
        if not char or not ball or not ball.Parent then
            showBox(false)
            return
        end

        ensureBox()
        local edge = math.clamp(hitboxSize, 2, 60)
        local size = Vector3.new(edge, edge, edge)
        if boxPart.Size ~= size then boxPart.Size = size end
        boxPart.CFrame = CFrame.new(ball.Position)
        showBox(HITBOX_SHOW)

    end)))
end)

-------------------------------------------------
-- BALL MANIPULATION
-- When the ball leaves your hands with real speed (a throw), its speed is multiplied once
-- (Throw Speed) and a share of gravity is cancelled while it flies (Ball Float), so it travels
-- faster and flatter. Drops and soft tosses are left alone.
-------------------------------------------------
section("ballMod", function()
    local function scan(container)
        for _, c in ipairs(container:GetChildren()) do
            if c:IsA("BasePart") then
                local n = c.Name:lower()
                if n == "football" or n == "footballmain" or n == "pigskin" then return c end
            elseif c:IsA("Tool") or c:IsA("Model") then
                local h = c:FindFirstChild("Handle")
                if h and h:IsA("BasePart") and toolBallHandle(h) then return h end
            end
        end
        return nil
    end

    -- the ball in your hands: a child of your character or of a hand
    local function myBall(char)
        local b = scan(char)
        if b then return b end
        for _, name in ipairs({"RightHand", "LeftHand", "Right Arm", "Left Arm"}) do
            local hand = char:FindFirstChild(name)
            b = hand and scan(hand)
            if b then return b end
        end
        return nil
    end

    local held, thrown, thrownAt, boosted = nil, nil, 0, false

    track(RunService.Heartbeat:Connect(guarded("ballMod", function(dt)
        if not BALLMOD_ENABLED then
            held, thrown = nil, nil
            return
        end
        local char = LocalPlayer.Character
        if not char then return end
        local now = os.clock()

        local mine = myBall(char)
        if mine then
            held, thrown = mine, nil
            return
        end

        -- the ball just left your hands: that is a throw
        if held and held.Parent and not held:IsDescendantOf(char) then
            thrown, thrownAt, boosted = held, now, false
        end
        held = nil
        if not thrown or not thrown.Parent then
            thrown = nil
            return
        end

        local age = now - thrownAt
        local vel = thrown.AssemblyLinearVelocity
        if age > 4 or (age > 0.5 and vel.Magnitude < 6) then
            thrown = nil
            return
        end

        if not boosted then
            if age > 0.03 and vel.Magnitude > 15 then
                thrown.AssemblyLinearVelocity = vel * math.clamp(throwBoost, 1, 3)
                boosted = true
            elseif age > 0.4 then
                thrown = nil -- it was a drop, not a throw
            end
            return
        end

        if ballFloat > 0 then
            thrown.AssemblyLinearVelocity = vel + Vector3.new(0, Workspace.Gravity * dt * (math.clamp(ballFloat, 0, 100) / 100), 0)
        end
    end)))
end)

-------------------------------------------------
-- GRAVITY
-- A steady force on YOUR character, so only you get lighter or heavier. The ball and other players
-- keep normal gravity. Under 100% = floaty, higher jumps and slower falls. Over 100% = heavy,
-- shorter jumps and fast falls. The force follows your mass, so it stays right if you pick things up.
-------------------------------------------------
section("gravity", function()
    local attach, force = nil, nil

    local function destroy()
        if force then pcall(function() force:Destroy() end) force = nil end
        if attach then pcall(function() attach:Destroy() end) attach = nil end
    end
    function FX.resetGravity()
        if force then force.Enabled = false end
    end

    local function build(hrp)
        destroy()
        attach = Instance.new("Attachment")
        attach.Name = "KashyyGravityAttachment"
        attach.Parent = hrp
        force = Instance.new("VectorForce")
        force.Name = "KashyyGravity"
        force.Attachment0 = attach
        force.RelativeTo = Enum.ActuatorRelativeTo.World
        force.ApplyAtCenterOfMass = true
        force.Force = Vector3.zero
        force.Enabled = false
        force.Parent = hrp
    end

    track(RunService.Heartbeat:Connect(guarded("gravity", function()
        local hrp = getHRP()
        if not GRAVITY_ENABLED or not hrp then
            if force then force.Enabled = false end
            return
        end
        if not force or force.Parent ~= hrp then build(hrp) end

        -- positive = lighter (pushes up), negative = heavier (pushes down)
        local lift = 1 - math.clamp(gravityPct, 10, 200) / 100
        force.Force = Vector3.new(0, hrp.AssemblyMass * Workspace.Gravity * lift, 0)
        force.Enabled = true
    end)))

    track(LocalPlayer.CharacterAdded:Connect(destroy))
end)

-------------------------------------------------
-- BOOST (ported from Freezy Hub)
-- Airborne while standing on top of another player's head or upper
-- torso: your vertical velocity is set to the boost power, once per jump.
-------------------------------------------------
section("boost", function()
    local MIN_ACTUAL_BOOST, MAX_ACTUAL_BOOST = 75, 999
    local TOP_CONTACT_TOLERANCE = 2.5

    local isAirborne = false
    local boostedThisJump = false
    local stateConn = nil

    local function getActualBoostStrength()
        if boostStrength <= 0 then
            return 0
        end
        return math.round(
            MIN_ACTUAL_BOOST
            + ((boostStrength - 1) / 49) * (MAX_ACTUAL_BOOST - MIN_ACTUAL_BOOST)
        )
    end

    local function isOnTopOfPart(hrp, part)
        if not hrp or not part or not part:IsA("BasePart") then
            return false
        end

        local relative = part.CFrame:PointToObjectSpace(hrp.Position)
        if math.abs(relative.X) > part.Size.X / 2 + 1 then return false end
        if math.abs(relative.Z) > part.Size.Z / 2 + 1 then return false end

        local topY = part.Position.Y + part.Size.Y / 2
        local rootBottomY = hrp.Position.Y - 2.5
        local verticalDistance = rootBottomY - topY

        return verticalDistance >= -1.5 and verticalDistance <= TOP_CONTACT_TOLERANCE
    end

    local function isOnTopOfPlayer(hrp, other)
        local targetCharacter = other.Character
        if not targetCharacter then
            return false
        end

        local head = targetCharacter:FindFirstChild("Head")
        if head and isOnTopOfPart(hrp, head) then
            return true
        end

        local upperTorso = targetCharacter:FindFirstChild("UpperTorso")
        if upperTorso and isOnTopOfPart(hrp, upperTorso) then
            return true
        end

        return false
    end

    function FX.resetBoost()
        boostedThisJump = false
    end

    track(RunService.Heartbeat:Connect(guarded("boost", function()
        if not BOOST_ENABLED or not isAirborne or boostedThisJump then return end

        local hrp = getHRP()
        if not hrp then return end

        local actualBoost = getActualBoostStrength()
        if actualBoost <= 0 then return end

        for _, targetPlayer in ipairs(Players:GetPlayers()) do
            if targetPlayer ~= LocalPlayer and targetPlayer.Parent == Players then
                if isOnTopOfPlayer(hrp, targetPlayer) then
                    boostedThisJump = true
                    local velocity = hrp.AssemblyLinearVelocity
                    hrp.AssemblyLinearVelocity = Vector3.new(velocity.X, actualBoost, velocity.Z)
                    return
                end
            end
        end
    end)))

    local function hookCharacter(char)
        if stateConn then
            pcall(function() stateConn:Disconnect() end)
            stateConn = nil
        end
        isAirborne = false
        boostedThisJump = false

        local hum = char:WaitForChild("Humanoid", 5)
        if not hum or not alive then return end

        stateConn = hum.StateChanged:Connect(function(_, state)
            if state == Enum.HumanoidStateType.Jumping
                or state == Enum.HumanoidStateType.Freefall then
                isAirborne = true
            elseif state == Enum.HumanoidStateType.Landed
                or state == Enum.HumanoidStateType.Running
                or state == Enum.HumanoidStateType.RunningNoPhysics then
                isAirborne = false
                boostedThisJump = false
            end
        end)
    end

    track(LocalPlayer.CharacterAdded:Connect(function(char)
        task.spawn(hookCharacter, char)
    end))
    if LocalPlayer.Character then
        task.spawn(hookCharacter, LocalPlayer.Character)
    end

    function FX.unhook()
        if stateConn then
            pcall(function() stateConn:Disconnect() end)
            stateConn = nil
        end
    end
end)

-------------------------------------------------
-- DIVE BOOST (ported from Freezy Hub)
-- Writes the game's DivePower NumberValue (default 2.2).
-------------------------------------------------
section("dive", function()
    local MIN_ACTUAL_DIVE, MAX_ACTUAL_DIVE = 2.2, 10
    local DEFAULT_DIVE = 2.2

    local function getActualDiveStrength()
        if diveStrength <= 0 then
            return 0
        end
        return MIN_ACTUAL_DIVE
            + ((diveStrength - 1) / 49) * (MAX_ACTUAL_DIVE - MIN_ACTUAL_DIVE)
    end

    local function eachDiveValue(fn)
        local replicated = LocalPlayer:FindFirstChild("Replicated")
        local gameId = replicated and replicated:FindFirstChild("GameID")
        if not gameId then return end

        local gid = tostring(gameId.Value)
        for _, folderName in ipairs({"Games", "MiniGames"}) do
            local folder = ReplicatedStorage:FindFirstChild(folderName)
            local gameFolder = folder and folder:FindFirstChild(gid)
            local params = gameFolder and gameFolder:FindFirstChild("GameParams")
            local value = params and params:FindFirstChild("DivePower")
            if value and value:IsA("NumberValue") then
                fn(value)
            end
        end
    end

    function FX.updateDive()
        if not DIVE_ENABLED then return end
        local actual = getActualDiveStrength()
        if actual <= 0 then return end
        eachDiveValue(function(value)
            if value.Value ~= actual then value.Value = actual end
        end)
    end

    function FX.resetDive()
        eachDiveValue(function(value) value.Value = DEFAULT_DIVE end)
    end

    local diveClock = 0
    track(RunService.Heartbeat:Connect(guarded("dive", function(dt)
        diveClock = diveClock + dt
        if diveClock < 0.2 then return end
        diveClock = 0
        FX.updateDive()
    end)))
end)

-------------------------------------------------
-- AUTO STICKY (exact code from Wave Hub's HeadHop)
-- Pull Strength and Stickiness come from the two sliders on the Auto Sticky tab.
-------------------------------------------------
section("sticky", function()
local player = LocalPlayer
local HeadHop = {}
do
	-- the two sliders in the menu are Wave's two settings (0 - 100 in the menu = 0 - 1 here)
	local settings = setmetatable({}, {
		__index = function(_, key)
			if key == "PullStrength" then return math.clamp(stickyPull / 100, 0, 1) end
			if key == "Stickiness" then return math.clamp(stickyStickiness / 100, 0, 1) end
			return nil
		end,
	})

	local CFG = {

		SearchRadius = 7,
		MaxBelow = 5,
		MaxAbove = 6,
		MaxPullSpeed = 60,
		PullForce = 15000,
		FastArrive = 0.7,
		MaxPullHeight = 10, -- only pull when you are within this many studs above their head

		StickForce = 60000,
		CenterPull = 2,
		MaxHeadOffset = 0.75, -- furthest from the center of their head it will hold you
		MaxFollowAbove = 8, -- stops following if your feet are more than this many studs above their head
		MaxFollowBelow = 4, -- stops following if your feet drop more than this below the top of their head
		MoveThreshold = 0.1,
	}

	local stickyOn = false
	local running = false
	local conns = {}
	local charConns = {}

	local character, humanoid, root
	local attach, pullMover, stickMover

	local pullTarget = nil
	local stickModel = nil
	local stickOffset = nil
	local lastContact = 0
	local lastTheirYaw = nil
	local jumpedOff = false
	local lastJumpRequest = 0
	local stickArmed = false -- only true after a jump you actually pressed

	local rayParams = RaycastParams.new()
	rayParams.FilterType = Enum.RaycastFilterType.Exclude

	local lastFindAt = 0

	-- other players' velocity is unreliable on your client: measure it from their movement
	local velSamples = {}
	local function measureVel(part)
		local now = os.clock()
		local pos = part.Position
		local sm = velSamples[part]
		if not sm then
			velSamples[part] = { pos = pos, t = now, vel = Vector3.zero }
			return Vector3.zero
		end
		local dtm = now - sm.t
		if dtm > 0.008 then
			local v = (pos - sm.pos) / dtm
			if v.Magnitude > 400 then v = sm.vel end
			sm.vel = sm.vel:Lerp(v, 0.5)
			sm.pos, sm.t = pos, now
		end
		return Vector3.new(sm.vel.X, 0, sm.vel.Z)
	end

	-- is this head up in the air (standing / jumping player) and not on the floor (tackled / diving)?
	local elevParams = RaycastParams.new()
	elevParams.FilterType = Enum.RaycastFilterType.Exclude
	local elevCache = {}
	local function elevated(head)
		local now = os.clock()
		local c = elevCache[head]
		if c and now - c.t < 0.15 then return c.v end
		local list = {}
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr.Character then table.insert(list, plr.Character) end
		end
		elevParams.FilterDescendantsInstances = list
		local res = workspace:Raycast(head.Position, Vector3.new(0, -40, 0), elevParams)
		local groundY = res and res.Position.Y or (head.Position.Y - 40)
		local v = (head.Position.Y + head.Size.Y / 2) - groundY >= 3
		elevCache[head] = { t = now, v = v }
		return v
	end

	local function isAlive(model)
		local hum = model and model:FindFirstChildOfClass("Humanoid")
		return hum and hum.Health > 0
	end

	local function legLength()
		local extra = (humanoid.RigType == Enum.HumanoidRigType.R6) and 2 or 0
		return root.Size.Y / 2 + humanoid.HipHeight + extra
	end

	local function findBestHead()
		if not root then return nil end
		local best, bestDist = nil, math.huge
		local fv = Vector3.new(root.AssemblyLinearVelocity.X, 0, root.AssemblyLinearVelocity.Z)
		if fv.Magnitude <= 3 then fv = Vector3.new(root.CFrame.LookVector.X, 0, root.CFrame.LookVector.Z) end
		local facing = fv.Magnitude > 0.01 and fv.Unit or Vector3.zero
		for _, other in ipairs(Players:GetPlayers()) do
			local char = other.Character
			if other ~= player and char and isAlive(char) then
				local head = char:FindFirstChild("Head")
				if head then
					local offset = head.Position - root.Position
					local flatDist = Vector3.new(offset.X, 0, offset.Z).Magnitude
					if flatDist <= CFG.SearchRadius
						and offset.Y >= -CFG.MaxBelow
						and offset.Y <= CFG.MaxAbove
						and elevated(head) then
						-- heads in front of you win over heads behind you
						local score = flatDist
						if facing.Magnitude > 0 and flatDist > 0.5 then
							score = flatDist * (1.6 - 0.6 * facing:Dot(Vector3.new(offset.X, 0, offset.Z).Unit))
						end
						if score < bestDist then best, bestDist = head, score end
					end
				end
			end
		end
		return best
	end

	-- walk up through helmets / gear models until we reach the actual player character
	local function characterFromPart(part)
		local model = part and part:FindFirstAncestorOfClass("Model")
		while model do
			if Players:GetPlayerFromCharacter(model) then return model end
			model = model:FindFirstAncestorOfClass("Model")
		end
		return nil
	end

	local function getStandingCharacter()
		local reach = legLength() + 1.5
		rayParams.FilterDescendantsInstances = { character }
		local dir = Vector3.new(0, -reach, 0)
		local result = workspace:Spherecast(root.Position, 1, dir, rayParams)
			or workspace:Raycast(root.Position, dir, rayParams)
		if result then
			local model = characterFromPart(result.Instance)
			if model and model ~= character and isAlive(model) then
				return model
			end
		end

		-- backup: is someone's head right under your feet? (works even if the game hides heads from raycasts)
		for _, other in ipairs(Players:GetPlayers()) do
			local char = other.Character
			if other ~= player and char and isAlive(char) then
				local head = char:FindFirstChild("Head")
				if head then
					local off = root.Position - head.Position
					local flat = Vector3.new(off.X, 0, off.Z).Magnitude
					local above = off.Y
					if flat < 2.5 and above > 0 and above < reach + head.Size.Y then
						return char
					end
				end
			end
		end
		return nil
	end

	local function headYawCFrame(model)
		local head = model:FindFirstChild("Head")
		local theirRoot = model:FindFirstChild("HumanoidRootPart") or head
		if not head then return nil end
		local look = theirRoot.CFrame.LookVector
		look = Vector3.new(look.X, 0, look.Z)
		if look.Magnitude < 0.01 then look = Vector3.new(0, 0, -1) end
		-- no turning: your spot is kept in world directions, so you don't spin when they turn
		return CFrame.new(head.Position), math.atan2(-look.X, -look.Z)
	end

	local holdingLastFrame = false

	local function releaseStick()
		stickModel, stickOffset, lastTheirYaw = nil, nil, nil
		if stickMover then stickMover.Enabled = false end
		holdingLastFrame = false
	end

	local function cleanupCharacter()
		for _, c in ipairs(charConns) do c:Disconnect() end
		table.clear(charConns)
		pullTarget = nil
		releaseStick()
		if pullMover then pullMover:Destroy() end
		if stickMover then stickMover:Destroy() end
		if attach then attach:Destroy() end
		attach, pullMover, stickMover = nil, nil, nil
		character, humanoid, root = nil, nil, nil
		jumpedOff = false
		stickArmed = false
	end

	local function onCharacterAdded(char)
		cleanupCharacter()
		local hum = char:WaitForChild("Humanoid", 10)
		local hrp = char:WaitForChild("HumanoidRootPart", 10)

		if not running or not hum or not hrp or player.Character ~= char then return end

		character, humanoid, root = char, hum, hrp

		attach = Instance.new("Attachment")
		attach.Name = "WaveHeadHopAttachment"
		attach.Parent = root

		pullMover = Instance.new("LinearVelocity")
		pullMover.Name = "WaveHeadHopPull"
		pullMover.Attachment0 = attach
		pullMover.RelativeTo = Enum.ActuatorRelativeTo.World
		pullMover.VelocityConstraintMode = Enum.VelocityConstraintMode.Plane
		pullMover.PrimaryTangentAxis = Vector3.new(1, 0, 0)
		pullMover.SecondaryTangentAxis = Vector3.new(0, 0, 1)
		pullMover.ForceLimitMode = Enum.ForceLimitMode.Magnitude
		pullMover.Enabled = false
		pullMover.Parent = root

		stickMover = Instance.new("AlignPosition")
		stickMover.Name = "WaveHeadHopStick"
		stickMover.Mode = Enum.PositionAlignmentMode.OneAttachment
		stickMover.Attachment0 = attach
		stickMover.ForceLimitMode = Enum.ForceLimitMode.PerAxis
		stickMover.Responsiveness = 200
		stickMover.MaxVelocity = math.huge
		stickMover.ApplyAtCenterOfMass = true
		stickMover.Enabled = false
		stickMover.Parent = root

		table.insert(charConns, humanoid.StateChanged:Connect(function(_, newState)
			if newState == Enum.HumanoidStateType.Jumping then
				-- only count jumps you actually pressed (not pushes / physics)
				if os.clock() - lastJumpRequest < 0.5 then
					jumpedOff = true
					stickArmed = true
					if stickyOn then
						pullTarget = findBestHead()
					end
				end
			elseif newState == Enum.HumanoidStateType.Landed
				or newState == Enum.HumanoidStateType.Running
				or newState == Enum.HumanoidStateType.Dead then
				pullTarget = nil
			end
		end))
	end

	local function updatePull(airborne, isMoving, moveDir)
		-- nobody was close at takeoff: keep looking while you are in the air
		if airborne and stickArmed and not stickModel
			and not (pullTarget and pullTarget.Parent and isAlive(pullTarget.Parent)) then
			local nowF = os.clock()
			if nowF - lastFindAt > 0.1 then
				lastFindAt = nowF
				pullTarget = findBestHead()
			end
		end

		if not (airborne and pullTarget and pullTarget.Parent and isAlive(pullTarget.Parent)
			and settings.PullStrength > 0) then
			pullMover.Enabled = false
			return
		end

		-- already on someone's head: the pull is done, stickiness takes over
		if stickModel or getStandingCharacter() then
			pullTarget = nil
			pullMover.Enabled = false
			return
		end

		local head = pullTarget
		local vel = root.AssemblyLinearVelocity
		local g = workspace.Gravity

		local standY = head.Position.Y + head.Size.Y / 2 + legLength()
		local dy = standY - root.Position.Y

		-- too high above their head: don't pull yet (kicks in as you fall into range)
		if -dy > CFG.MaxPullHeight then
			pullMover.Enabled = false
			return
		end

		local disc = vel.Y * vel.Y - 2 * g * dy
		local t
		if disc >= 0 then
			t = (vel.Y + math.sqrt(disc)) / g
		else
			t = math.max(vel.Y / g, 0) + 0.1
		end
		t = t * (1 - CFG.FastArrive * settings.PullStrength)
		t = math.max(t, 0.05)

		local headVel = measureVel(head)
		local aim = head.Position + Vector3.new(headVel.X, 0, headVel.Z) * t
		local flat = Vector3.new(aim.X - root.Position.X, 0, aim.Z - root.Position.Z)

		local needed = flat / t + Vector3.new(headVel.X, 0, headVel.Z) * 0.5
		local capSpeed = math.max(CFG.MaxPullSpeed, headVel.Magnitude * 1.3 + 10)
		if needed.Magnitude > capSpeed then
			needed = needed.Unit * capSpeed
		end

		-- pull strength = how much it bends your path toward their head:
		-- 100% = straight at the head, 50% = halfway, 1% = barely changes where you were going
		local ps = math.clamp(settings.PullStrength, 0, 1)
		local myFlat = Vector3.new(vel.X, 0, vel.Z)
		local aimVel = myFlat:Lerp(needed, ps)

		pullMover.PlaneVelocity = Vector2.new(aimVel.X, aimVel.Z)
		pullMover.MaxForce = root.AssemblyMass * CFG.PullForce * ps * ps
		pullMover.Enabled = true
	end

	local function updateStick(dt, isMoving)
		if settings.Stickiness <= 0 or jumpedOff or not stickArmed then
			releaseStick()
			return
		end

		local now = os.clock()
		local under = getStandingCharacter()

		if under then
			if under ~= stickModel then
				releaseStick()
				stickModel = under
			end
			lastContact = now
		elseif stickModel then
			-- infinite grace: never times out, only lets go if they die
			-- (or you leave the height window below)
			if not isAlive(stickModel) then
				releaseStick()
				return
			end
		else
			return
		end

		-- only follow while your feet are between just under the top of their head
		-- and 5 studs above it
		local theirHeadPart = stickModel:FindFirstChild("Head")
		if theirHeadPart then
			local headTop = theirHeadPart.Position.Y + theirHeadPart.Size.Y / 2
			local feet = root.Position.Y - legLength()
			local gap = feet - headTop
			if gap > CFG.MaxFollowAbove or gap < -CFG.MaxFollowBelow then
				releaseStick()
				return
			end
		end

		local yawCF, theirYaw = headYawCFrame(stickModel)
		if not yawCF then
			releaseStick()
			return
		end

		if isMoving then
			-- you're walking: don't hold you in place
			stickMover.Enabled = false
			holdingLastFrame = false
			if not under then
				-- walked off their head on purpose: let go
				releaseStick()
				stickArmed = false
				return
			end
			-- still on their head: remember your new spot so it holds you there when you stop
			local rel = yawCF:PointToObjectSpace(root.Position)
			stickOffset = Vector3.new(rel.X, 0, rel.Z)
			lastTheirYaw = theirYaw
			return
		end

		if not stickOffset then
			local rel = yawCF:PointToObjectSpace(root.Position)
			stickOffset = Vector3.new(rel.X, 0, rel.Z)
		end

		stickOffset = stickOffset * (1 - math.clamp(dt * CFG.CenterPull * settings.Stickiness, 0, 1))
		-- keep you over their HEAD, not their shoulder/torso (eased in, not snapped)
		if stickOffset.Magnitude > CFG.MaxHeadOffset then
			local newMag = math.max(CFG.MaxHeadOffset, stickOffset.Magnitude - 8 * dt)
			stickOffset = stickOffset.Unit * newMag
		end

		-- carry you by moving your position with their head, and give you exactly their
		-- sideways speed, so relative to their head you're standing still (not walking)
		stickMover.Enabled = false
		local target = yawCF:PointToWorldSpace(stickOffset)
		local cur = root.Position
		local goal = Vector3.new(target.X, cur.Y, target.Z)
		-- stickiness = how fast it re-corrects you back over their head:
		-- 100% = held exactly, 50% = firm but soft, ~5-10% = barely holds, easy to fall off
		local s = math.clamp(settings.Stickiness, 0, 1)
		local perFrame = s * s -- strength per frame at 60 fps
		local alpha = 1 - (1 - perFrame) ^ (dt * 60) -- same feel at any fps
		local newPos = cur:Lerp(goal, alpha)
		root.CFrame = CFrame.new(newPos) * root.CFrame.Rotation
		local theirHead = stickModel:FindFirstChild("Head")
		local tv = theirHead and measureVel(theirHead) or Vector3.zero
		local v = root.AssemblyLinearVelocity
		if not holdingLastFrame then
			-- just started holding you (landed, or stopped walking): drop your leftover
			-- walking speed so you're not moving relative to them (not counted as walking)
			v = Vector3.new(tv.X, v.Y, tv.Z)
			holdingLastFrame = true
		end
		-- only partly take on their speed at low stickiness, so you can slide off
		local flatV = Vector3.new(v.X, 0, v.Z):Lerp(Vector3.new(tv.X, 0, tv.Z), alpha)
		root.AssemblyLinearVelocity = Vector3.new(flatV.X, v.Y, flatV.Z)

		lastTheirYaw = theirYaw
	end

	local function step(dt)
		if not (character and humanoid and root and pullMover and stickMover and humanoid.Health > 0) then
			return
		end

		local moveDir = humanoid.MoveDirection
		local isMoving = moveDir.Magnitude > CFG.MoveThreshold
		local state = humanoid:GetState()
		local airborne = state == Enum.HumanoidStateType.Jumping or state == Enum.HumanoidStateType.Freefall

		if stickyOn then
			updatePull(airborne, isMoving, moveDir)
			updateStick(dt, isMoving)
		else
			pullTarget = nil
			pullMover.Enabled = false
			releaseStick()
		end

		-- back on normal ground (not a head): need a new jump before it sticks again
		if stickArmed and not airborne and not stickModel and not getStandingCharacter()
			and os.clock() - lastJumpRequest > 0.5 then
			stickArmed = false
		end

		-- count as landed once you're on the ground, or on someone's head and no longer rising
		-- (Roblox often still says "falling" while you're standing on a head)
		if jumpedOff and (not airborne
			or (getStandingCharacter() and root.AssemblyLinearVelocity.Y <= 0.5)) then
			jumpedOff = false
		end
	end

	local function start()
		if running then return end
		running = true
		table.insert(conns, player.CharacterAdded:Connect(onCharacterAdded))
		table.insert(conns, RunService.Heartbeat:Connect(step))
		table.insert(conns, UserInputService.JumpRequest:Connect(function()
			lastJumpRequest = os.clock()
			stickArmed = true
		end))
		if player.Character then
			task.spawn(onCharacterAdded, player.Character)
		end
	end

	local function stop()
		running = false
		for _, c in ipairs(conns) do c:Disconnect() end
		table.clear(conns)
		cleanupCharacter()
	end

	local function refresh()
		if stickyOn then start() else stop() end
	end

	function HeadHop.EnableSticky()
		stickyOn = true
		refresh()
	end
	function HeadHop.DisableSticky()
		stickyOn = false
		pullTarget = nil
		if pullMover then pullMover.Enabled = false end
		releaseStick()
		refresh()
	end

	function HeadHop.IsLocked()
		return stickModel ~= nil
	end
end

-- hooks for the menu toggle, the HUD and unload
function FX.stickyOn(on)
	if on then HeadHop.EnableSticky() else HeadHop.DisableSticky() end
end
function FX.stickyLocked()
	return HeadHop.IsLocked()
end
end)

-------------------------------------------------
-- ANTI AFK
-------------------------------------------------
section("afk", function()
    local VU = game:GetService("VirtualUser")
    track(LocalPlayer.Idled:Connect(function()
        if ANTIAFK_ENABLED then
            pcall(function()
                VU:CaptureController()
                VU:ClickButton2(Vector2.new(0, 0))
            end)
        end
    end))
end)

-------------------------------------------------
-- WINDOW
-------------------------------------------------
local UI = {}
local registry = {}
local binds = {}
local listening = nil
local defaultsSnapshot = {}
local pageRows = {}
local P = {}
local tabs = {}
local tabOrder = {}
local focusPage
local activeTab = nil
local orderCounter = 0
local menuOpen = false
local closeToken = 0
local minimized = false

local WIN_W, WIN_H = 640, 460

-- shrink automatically on small screens (phones)
do
    local cam = Workspace.CurrentCamera
    if cam then
        local vp = cam.ViewportSize
        if vp.X < 720 or vp.Y < 520 then
            uiScale = math.max(0.55, math.min(vp.X / 700, vp.Y / 500, 1))
        end
    end
end

local mainGui = Instance.new("ScreenGui")
mainGui.Name = "Kashyy Hub"
mainGui.ResetOnSpawn = false
mainGui.IgnoreGuiInset = true
mainGui.DisplayOrder = 50
mainGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
mainGui.Enabled = false
mainGui.Parent = PlayerGui

local win = Instance.new("CanvasGroup")
win.Name = "Window"
win.AnchorPoint = Vector2.new(0.5, 0.5)
win.Position = UDim2.fromScale(0.5, 0.5)
win.Size = UDim2.fromOffset(WIN_W, WIN_H)
win.BackgroundColor3 = C.bg
win.BorderSizePixel = 0
win.GroupTransparency = 1
win.Parent = mainGui
Instance.new("UICorner", win).CornerRadius = UDim.new(0, 14)
do
local winStroke = Instance.new("UIStroke", win)
winStroke.Color = C.stroke
winStroke.Thickness = 1.5
end

local winScale = Instance.new("UIScale", win)
winScale.Scale = uiScale

local function nextOrder()
    orderCounter = orderCounter + 1
    return orderCounter
end

local function addHover(btn, base, over)
    btn.MouseEnter:Connect(function()
        TweenService:Create(btn, HOVER_TWEEN, {BackgroundColor3 = over}):Play()
    end)
    btn.MouseLeave:Connect(function()
        TweenService:Create(btn, HOVER_TWEEN, {BackgroundColor3 = base}):Play()
    end)
end

-- header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 52)
header.BackgroundColor3 = C.panel
header.BorderSizePixel = 0
header.Parent = win

do
local accentLine = Instance.new("Frame")
accentLine.Size = UDim2.new(1, 0, 0, 2)
accentLine.Position = UDim2.new(0, 0, 1, -2)
accentLine.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
accentLine.BorderSizePixel = 0
accentLine.Parent = header
local accentGrad = Instance.new("UIGradient", accentLine)
onAccent(function(c)
    accentGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, c),
        ColorSequenceKeypoint.new(1, Color3.new(c.R * 0.3, c.G * 0.3, c.B * 0.3)),
    })
end)

local titleLabel = Instance.new("TextLabel")
titleLabel.Position = UDim2.fromOffset(16, 6)
titleLabel.Size = UDim2.fromOffset(240, 24)
titleLabel.BackgroundTransparency = 1
titleLabel.RichText = true
titleLabel.TextColor3 = C.text
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 20
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = header
titleLabel.Text = 'Kashyy <font color="#8c8c8c">Hub</font>'

local subtitle = Instance.new("TextLabel")
subtitle.Position = UDim2.fromOffset(16, 31)
subtitle.Size = UDim2.fromOffset(300, 14)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Universe Football"
subtitle.TextColor3 = C.sub
subtitle.Font = Enum.Font.Gotham
subtitle.TextSize = 12
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.Parent = header
end


local function headerButton(text, offset)
    local b = Instance.new("TextButton")
    b.AnchorPoint = Vector2.new(1, 0.5)
    b.Position = UDim2.new(1, offset, 0.5, -1)
    b.Size = UDim2.fromOffset(30, 30)
    b.BackgroundColor3 = C.row
    b.Text = text
    b.TextColor3 = C.text
    b.Font = Enum.Font.GothamBold
    b.TextSize = 14
    b.AutoButtonColor = false
    b.Parent = header
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
    addHover(b, C.row, C.hover)
    return b
end
local closeBtn = headerButton("X", -12)
local minBtn = headerButton("-", -48)

-- body
local body = Instance.new("Frame")
body.Position = UDim2.fromOffset(0, 52)
body.Size = UDim2.new(1, 0, 1, -52)
body.BackgroundTransparency = 1
body.Parent = win

local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 156, 1, 0)
sidebar.BackgroundColor3 = C.panel
sidebar.BorderSizePixel = 0
sidebar.Parent = body
do
local sideLine = Instance.new("Frame")
sideLine.Position = UDim2.new(1, -1, 0, 0)
sideLine.Size = UDim2.new(0, 1, 1, 0)
sideLine.BackgroundColor3 = C.stroke
sideLine.BorderSizePixel = 0
sideLine.Parent = sidebar
end


local tabList = Instance.new("Frame")
tabList.Position = UDim2.fromOffset(8, 10)
tabList.Size = UDim2.new(1, -16, 1, -84)
tabList.BackgroundTransparency = 1
tabList.Parent = sidebar
do
local tabLayout = Instance.new("UIListLayout", tabList)
tabLayout.Padding = UDim.new(0, 4)
tabLayout.SortOrder = Enum.SortOrder.LayoutOrder
end


-- user card
do
local footer = Instance.new("Frame")
footer.AnchorPoint = Vector2.new(0, 1)
footer.Position = UDim2.new(0, 8, 1, -8)
footer.Size = UDim2.new(1, -16, 0, 54)
footer.BackgroundColor3 = C.row
footer.BorderSizePixel = 0
footer.Parent = sidebar
Instance.new("UICorner", footer).CornerRadius = UDim.new(0, 10)
local footStroke = Instance.new("UIStroke", footer)
footStroke.Color = C.stroke
footStroke.Thickness = 1

local avatar = Instance.new("ImageLabel")
avatar.Position = UDim2.fromOffset(8, 9)
avatar.Size = UDim2.fromOffset(36, 36)
avatar.BackgroundColor3 = C.off
avatar.BorderSizePixel = 0
avatar.Parent = footer
Instance.new("UICorner", avatar).CornerRadius = UDim.new(1, 0)
task.spawn(function()
    pcall(function()
        avatar.Image = Players:GetUserThumbnailAsync(
            LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
    end)
end)

local nameLabel = Instance.new("TextLabel")
nameLabel.Position = UDim2.fromOffset(52, 9)
nameLabel.Size = UDim2.new(1, -58, 0, 16)
nameLabel.BackgroundTransparency = 1
nameLabel.Text = LocalPlayer.DisplayName
nameLabel.TextColor3 = C.text
nameLabel.Font = Enum.Font.GothamBold
nameLabel.TextSize = 12
nameLabel.TextXAlignment = Enum.TextXAlignment.Left
nameLabel.TextTruncate = Enum.TextTruncate.AtEnd
nameLabel.Parent = footer

HUD.stat = Instance.new("TextLabel")
HUD.stat.Position = UDim2.fromOffset(52, 27)
HUD.stat.Size = UDim2.new(1, -58, 0, 14)
HUD.stat.BackgroundTransparency = 1
HUD.stat.Text = "loading"
HUD.stat.TextColor3 = C.sub
HUD.stat.Font = Enum.Font.Gotham
HUD.stat.TextSize = 11
HUD.stat.TextXAlignment = Enum.TextXAlignment.Left
HUD.stat.Parent = footer
end


-- content
local contentArea = Instance.new("Frame")
contentArea.Position = UDim2.fromOffset(156, 0)
contentArea.Size = UDim2.new(1, -156, 1, 0)
contentArea.BackgroundTransparency = 1
contentArea.Parent = body

local pageHeader = Instance.new("Frame")
pageHeader.Position = UDim2.fromOffset(16, 12)
pageHeader.Size = UDim2.new(1, -32, 0, 40)
pageHeader.BackgroundTransparency = 1
pageHeader.Parent = contentArea

local pageTitle = Instance.new("TextLabel")
pageTitle.Size = UDim2.new(0.55, 0, 0, 24)
pageTitle.BackgroundTransparency = 1
pageTitle.TextColor3 = C.text
pageTitle.Font = Enum.Font.GothamBold
pageTitle.TextSize = 20
pageTitle.TextXAlignment = Enum.TextXAlignment.Left
pageTitle.Parent = pageHeader

local pageSub = Instance.new("TextLabel")
pageSub.Position = UDim2.fromOffset(0, 25)
pageSub.Size = UDim2.new(0.6, 0, 0, 14)
pageSub.BackgroundTransparency = 1
pageSub.TextColor3 = C.sub
pageSub.Font = Enum.Font.Gotham
pageSub.TextSize = 12
pageSub.TextXAlignment = Enum.TextXAlignment.Left
pageSub.Parent = pageHeader

local pageHolder = Instance.new("Frame")
pageHolder.Position = UDim2.fromOffset(16, 62)
pageHolder.Size = UDim2.new(1, -32, 1, -72)
pageHolder.BackgroundTransparency = 1
pageHolder.ClipsDescendants = true
pageHolder.Parent = contentArea

-- tabs
local function refreshTabs()
    for n, t in pairs(tabs) do
        local a = (n == activeTab)
        t.bar.Visible = a
        t.btn.BackgroundTransparency = a and 0 or 1
        t.label.TextColor3 = a and accent or C.text
    end
end
onAccent(function() refreshTabs() end)

local function selectTab(name)
    activeTab = name
    for n, t in pairs(tabs) do
        t.page.Visible = (n == name)
    end
    local t = tabs[name]
    pageTitle.Text = name
    pageSub.Text = t and t.sub or ""
    refreshTabs()
end

local function createTab(name, sub)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 36)
    btn.BackgroundColor3 = C.hover
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.AutoButtonColor = false
    btn.LayoutOrder = nextOrder()
    btn.Parent = tabList
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

    local bar = Instance.new("Frame")
    bar.AnchorPoint = Vector2.new(0, 0.5)
    bar.Position = UDim2.new(0, 0, 0.5, 0)
    bar.Size = UDim2.fromOffset(3, 20)
    bar.BorderSizePixel = 0
    bar.Visible = false
    bar.Parent = btn
    paint(bar, "BackgroundColor3")
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local label = Instance.new("TextLabel")
    label.Position = UDim2.fromOffset(14, 0)
    label.Size = UDim2.new(1, -18, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = name
    label.TextColor3 = C.text
    label.Font = Enum.Font.GothamMedium
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = btn

    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = C.stroke
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page.Parent = pageHolder
    local l = Instance.new("UIListLayout", page)
    l.Padding = UDim.new(0, 8)
    l.SortOrder = Enum.SortOrder.LayoutOrder
    local p = Instance.new("UIPadding", page)
    p.PaddingRight = UDim.new(0, 8)
    p.PaddingBottom = UDim.new(0, 10)

    local dot = Instance.new("Frame")
    dot.AnchorPoint = Vector2.new(1, 0.5)
    dot.Position = UDim2.new(1, -12, 0.5, 0)
    dot.Size = UDim2.fromOffset(7, 7)
    dot.BorderSizePixel = 0
    dot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    dot.Visible = false
    dot.Parent = btn
    Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

    pageRows[page] = {}
    table.insert(tabOrder, name)
    tabs[name] = {btn = btn, bar = bar, label = label, page = page, sub = sub, dot = dot}

    btn.Activated:Connect(function() selectTab(name) end)
    btn.MouseEnter:Connect(function()
        if activeTab ~= name then
            TweenService:Create(btn, HOVER_TWEEN, {BackgroundTransparency = 0.6}):Play()
        end
    end)
    btn.MouseLeave:Connect(function()
        if activeTab ~= name then
            TweenService:Create(btn, HOVER_TWEEN, {BackgroundTransparency = 1}):Play()
        end
    end)
    return page
end

-------------------------------------------------
-- UI BUILDING BLOCKS
-------------------------------------------------
local function newRow(page, height, key)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, height or 42)
    row.BackgroundColor3 = C.row
    row.BorderSizePixel = 0
    row.LayoutOrder = nextOrder()
    row.Parent = page
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
    local s = Instance.new("UIStroke", row)
    s.Color = C.stroke
    s.Thickness = 1
    row.MouseEnter:Connect(function()
        TweenService:Create(row, HOVER_TWEEN, {BackgroundColor3 = C.hover}):Play()
    end)
    row.MouseLeave:Connect(function()
        TweenService:Create(row, HOVER_TWEEN, {BackgroundColor3 = C.row}):Play()
    end)
    local list = pageRows[page]
    if list then
        table.insert(list, {frame = row, key = (key or ""):lower()})
    end
    return row
end

local function makeLabels(row, name, desc, rightReserve)
    local hasDesc = desc ~= nil and desc ~= ""
    local lab = Instance.new("TextLabel")
    lab.Position = UDim2.fromOffset(14, hasDesc and 8 or 0)
    lab.Size = UDim2.new(1, -(14 + rightReserve), 0, hasDesc and 18 or row.Size.Y.Offset)
    lab.BackgroundTransparency = 1
    lab.Text = name
    lab.TextColor3 = C.text
    lab.Font = Enum.Font.GothamMedium
    lab.TextSize = 13
    lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.TextTruncate = Enum.TextTruncate.AtEnd
    lab.Parent = row
    if hasDesc then
        local d = Instance.new("TextLabel")
        d.Position = UDim2.fromOffset(14, 28)
        d.Size = UDim2.new(1, -(14 + rightReserve), 0, 16)
        d.BackgroundTransparency = 1
        d.Text = desc
        d.TextColor3 = C.sub
        d.Font = Enum.Font.Gotham
        d.TextSize = 11
        d.TextXAlignment = Enum.TextXAlignment.Left
        d.TextTruncate = Enum.TextTruncate.AtEnd
        d.Parent = row
    end
    return lab
end

function UI.section(page, text)
    local f = Instance.new("Frame")
    f.Size = UDim2.new(1, 0, 0, 24)
    f.BackgroundTransparency = 1
    f.LayoutOrder = nextOrder()
    f.Parent = page
    local lab = Instance.new("TextLabel")
    lab.Position = UDim2.fromOffset(2, 0)
    lab.Size = UDim2.new(1, 0, 0, 20)
    lab.BackgroundTransparency = 1
    lab.Text = string.upper(text)
    lab.Font = Enum.Font.GothamBold
    lab.TextSize = 11
    lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.Parent = f
    paint(lab, "TextColor3")
    local line = Instance.new("Frame")
    line.Position = UDim2.new(0, 0, 1, -2)
    line.Size = UDim2.new(1, 0, 0, 1)
    line.BackgroundColor3 = C.stroke
    line.BorderSizePixel = 0
    line.Parent = f
    local list = pageRows[page]
    if list then table.insert(list, {frame = f, key = "", header = true}) end
end

local function keyText(k)
    return k and k.Name or "None"
end

-- a key chip on a row: click it, press a key or a controller button (Esc clears). Starts unbound.
local function addKeyChip(row, id, action, rightOffset)
    local bind = {key = nil, action = action}
    local chip = Instance.new("TextButton")
    chip.AnchorPoint = Vector2.new(1, 0.5)
    chip.Position = UDim2.new(1, rightOffset, 0.5, 0)
    chip.Size = UDim2.fromOffset(84, 24)
    chip.BackgroundColor3 = C.bg
    chip.Text = keyText(nil)
    chip.TextColor3 = C.sub
    chip.Font = Enum.Font.GothamMedium
    chip.TextSize = 11
    chip.TextTruncate = Enum.TextTruncate.AtEnd
    chip.AutoButtonColor = false
    chip.Parent = row
    Instance.new("UICorner", chip).CornerRadius = UDim.new(0, 6)
    local cst = Instance.new("UIStroke", chip)
    cst.Color = C.stroke
    cst.Thickness = 1
    addHover(chip, C.bg, C.hover)
    bind.chip = chip

    chip.Activated:Connect(function()
        if listening then
            listening.chip.Text = keyText(listening.key)
            listening.chip.TextColor3 = C.sub
        end
        chip.Text = "press a key"
        chip.TextColor3 = accent
        listening = bind
    end)
    table.insert(binds, bind)

    registry[id .. "Key"] = {
        get = function() return bind.key and bind.key.Name or "" end,
        set = function(v)
            local ok, k = pcall(function() return Enum.KeyCode[tostring(v)] end)
            bind.key = (ok and k and k ~= Enum.KeyCode.Unknown) and k or nil
            chip.Text = keyText(bind.key)
        end,
    }
end

function UI.toggle(page, name, desc, state, onChange, id)
    local hasDesc = desc ~= nil and desc ~= ""
    local row = newRow(page, hasDesc and 54 or 42, name .. " " .. (desc or ""))
    local bindable = id ~= nil
    makeLabels(row, name, desc, bindable and 164 or 80)

    local switch = Instance.new("TextButton")
    switch.AnchorPoint = Vector2.new(1, 0.5)
    switch.Position = UDim2.new(1, -12, 0.5, 0)
    switch.Size = UDim2.fromOffset(44, 24)
    switch.Text = ""
    switch.AutoButtonColor = false
    switch.Parent = row
    Instance.new("UICorner", switch).CornerRadius = UDim.new(1, 0)

    local knob = Instance.new("Frame")
    knob.AnchorPoint = Vector2.new(0, 0.5)
    knob.Size = UDim2.fromOffset(18, 18)
    knob.BorderSizePixel = 0
    knob.Parent = switch
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local knobOn, knobOff = UDim2.new(1, -21, 0.5, 0), UDim2.new(0, 3, 0.5, 0)
    local tinfo = TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local function refresh(animate)
        local swGoal = {BackgroundColor3 = state and accent or C.off}
        local knGoal = {Position = state and knobOn or knobOff,
            BackgroundColor3 = state and BLACK or C.text}
        if animate then
            TweenService:Create(switch, tinfo, swGoal):Play()
            TweenService:Create(knob, tinfo, knGoal):Play()
        else
            switch.BackgroundColor3 = swGoal.BackgroundColor3
            knob.Position = knGoal.Position
            knob.BackgroundColor3 = knGoal.BackgroundColor3
        end
    end
    refresh(false)
    onAccent(function() refresh(false) end)

    local obj = {}
    function obj.set(s, silent)
        state = s and true or false
        refresh(true)
        onChange(state)
        if not silent then
            toast(name .. ": " .. (state and "ON" or "OFF"), state and "good" or "bad")
        end
    end
    switch.Activated:Connect(function() obj.set(not state) end)

    -- key chip: press the key to flip this toggle from anywhere in the game
    if bindable then
        addKeyChip(row, id, function() obj.set(not state) end, -64)
    end

    if id then
        registry[id] = {
            get = function() return state end,
            set = function(v) obj.set(v and true or false, true) end,
        }
    end
    return obj
end

function UI.button(page, name, desc, onRun, buttonText, id)
    local hasDesc = desc ~= nil and desc ~= ""
    local row = newRow(page, hasDesc and 54 or 42, name .. " " .. (desc or ""))
    makeLabels(row, name, desc, id and 190 or 100)

    local run = Instance.new("TextButton")
    run.AnchorPoint = Vector2.new(1, 0.5)
    run.Position = UDim2.new(1, -12, 0.5, 0)
    run.Size = UDim2.fromOffset(72, 26)
    run.Text = buttonText or "Run"
    run.TextColor3 = C.bg
    run.Font = Enum.Font.GothamBold
    run.TextSize = 12
    run.AutoButtonColor = false
    run.Parent = row
    Instance.new("UICorner", run).CornerRadius = UDim.new(0, 8)
    paint(run, "BackgroundColor3")
    run.MouseEnter:Connect(function()
        TweenService:Create(run, HOVER_TWEEN, {BackgroundTransparency = 0.2}):Play()
    end)
    run.MouseLeave:Connect(function()
        TweenService:Create(run, HOVER_TWEEN, {BackgroundTransparency = 0}):Play()
    end)
    run.Activated:Connect(onRun)
    if id then addKeyChip(row, id, onRun, -92) end
end

function UI.slider(page, name, minV, maxV, default, decimals, onChange, id)
    local row = newRow(page, 58, name)

    local lab = Instance.new("TextLabel")
    lab.Position = UDim2.fromOffset(14, 8)
    lab.Size = UDim2.new(1, -110, 0, 18)
    lab.BackgroundTransparency = 1
    lab.Text = name
    lab.TextColor3 = C.text
    lab.Font = Enum.Font.GothamMedium
    lab.TextSize = 13
    lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.TextTruncate = Enum.TextTruncate.AtEnd
    lab.Parent = row

    local valBox = Instance.new("TextBox")
    valBox.AnchorPoint = Vector2.new(1, 0)
    valBox.Position = UDim2.new(1, -12, 0, 6)
    valBox.Size = UDim2.fromOffset(70, 22)
    valBox.BackgroundColor3 = C.bg
    valBox.Font = Enum.Font.GothamBold
    valBox.TextSize = 12
    valBox.ClearTextOnFocus = false
    valBox.Parent = row
    Instance.new("UICorner", valBox).CornerRadius = UDim.new(0, 6)
    paint(valBox, "TextColor3")

    local bar = Instance.new("Frame")
    bar.Position = UDim2.fromOffset(14, 40)
    bar.Size = UDim2.new(1, -28, 0, 6)
    bar.BackgroundColor3 = C.off
    bar.BorderSizePixel = 0
    bar.Parent = row
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0, 0, 1, 0)
    fill.BorderSizePixel = 0
    fill.Parent = bar
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)
    paint(fill, "BackgroundColor3")

    local knob = Instance.new("Frame")
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Size = UDim2.fromOffset(14, 14)
    knob.BackgroundColor3 = C.text
    knob.BorderSizePixel = 0
    knob.Parent = bar
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local hit = Instance.new("TextButton")
    hit.Position = UDim2.fromOffset(14, 30)
    hit.Size = UDim2.new(1, -28, 0, 26)
    hit.BackgroundTransparency = 1
    hit.Text = ""
    hit.Parent = row

    local mult = 10 ^ decimals
    local fmt = "%." .. tostring(decimals) .. "f"
    local value = default

    local function visual()
        local a = math.clamp((value - minV) / (maxV - minV), 0, 1)
        fill.Size = UDim2.new(a, 0, 1, 0)
        knob.Position = UDim2.new(a, 0, 0.5, 0)
        valBox.Text = string.format(fmt, value)
    end
    visual()

    local function setValue(v)
        v = math.floor(v * mult + 0.5) / mult
        v = math.clamp(v, minV, maxV)
        if v == value then visual() return end
        value = v
        visual()
        onChange(value)
    end

    valBox.FocusLost:Connect(function()
        local n = tonumber(valBox.Text)
        if n then setValue(n) else visual() end
    end)

    local function setFromX(x)
        local a = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
        setValue(minV + (maxV - minV) * a)
    end

    local sliding = false
    hit.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            sliding = true
            setFromX(input.Position.X)
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            setFromX(input.Position.X)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            sliding = false
        end
    end))

    -- controller: select the slider, then D-Pad left / right changes it (hold to repeat)
    do
        local selected, heldDir, token = false, 0, 0
        local step = math.max((maxV - minV) / 40, 1 / mult)
        hit.SelectionBehaviorLeft = Enum.SelectionBehavior.Stop
        hit.SelectionBehaviorRight = Enum.SelectionBehavior.Stop
        valBox.Selectable = false
        hit.SelectionGained:Connect(function() selected = true end)
        hit.SelectionLost:Connect(function() selected, heldDir = false, 0 end)
        track(UserInputService.InputBegan:Connect(function(input)
            if not selected then return end
            local dir = 0
            if input.KeyCode == Enum.KeyCode.DPadLeft then dir = -1
            elseif input.KeyCode == Enum.KeyCode.DPadRight then dir = 1 end
            if dir == 0 then return end
            heldDir = dir
            token = token + 1
            local my = token
            setValue(value + dir * step)
            task.spawn(function()
                task.wait(0.35)
                while alive and selected and heldDir == dir and token == my do
                    setValue(value + dir * step)
                    task.wait(0.06)
                end
            end)
        end))
        track(UserInputService.InputEnded:Connect(function(input)
            if input.KeyCode == Enum.KeyCode.DPadLeft or input.KeyCode == Enum.KeyCode.DPadRight then
                heldDir = 0
            end
        end))
    end

    if id then
        registry[id] = {
            get = function() return value end,
            set = function(v)
                v = tonumber(v)
                if v then setValue(v) end
            end,
        }
    end
end

function UI.info(page, text, height)
    local row = newRow(page, height or 40, text)
    local lab = Instance.new("TextLabel")
    lab.Position = UDim2.fromOffset(14, 0)
    lab.Size = UDim2.new(1, -28, 1, 0)
    lab.BackgroundTransparency = 1
    lab.Text = text
    lab.TextColor3 = C.sub
    lab.Font = Enum.Font.Gotham
    lab.TextSize = 12
    lab.TextWrapped = true
    lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.Parent = row
    return lab
end

function UI.input(page, name, default, onSet, id, placeholder)
    local row = newRow(page, 42, name)
    makeLabels(row, name, nil, 170)
    local box = Instance.new("TextBox")
    box.AnchorPoint = Vector2.new(1, 0.5)
    box.Position = UDim2.new(1, -12, 0.5, 0)
    box.Size = UDim2.fromOffset(150, 26)
    box.BackgroundColor3 = C.bg
    box.Text = default
    box.PlaceholderText = placeholder or "auto"
    box.PlaceholderColor3 = C.sub
    box.TextColor3 = C.text
    box.Font = Enum.Font.GothamMedium
    box.TextSize = 12
    box.ClearTextOnFocus = false
    box.Parent = row
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 6)
    local s = Instance.new("UIStroke", box)
    s.Color = C.stroke
    s.Thickness = 1
    box.FocusLost:Connect(function() onSet(box.Text) end)
    if id then
        registry[id] = {
            get = function() return box.Text end,
            set = function(v)
                box.Text = tostring(v)
                onSet(box.Text)
            end,
        }
    end
    return box
end

-- white outline on whatever the controller has selected
local function skinSelection(root)
    for _, d in ipairs(root:GetDescendants()) do
        if (d:IsA("TextButton") or d:IsA("TextBox")) and not d:GetAttribute("KSkin") then
            d:SetAttribute("KSkin", true)
            local f = Instance.new("Frame")
            f.BackgroundTransparency = 1
            f.BorderSizePixel = 0
            f.Position = UDim2.fromOffset(-3, -3)
            f.Size = UDim2.new(1, 6, 1, 6)
            local st = Instance.new("UIStroke", f)
            st.Color = Color3.fromRGB(255, 255, 255)
            st.Thickness = 2
            Instance.new("UICorner", f).CornerRadius = UDim.new(0, 10)
            d.SelectionImageObject = f
        end
    end
end

-------------------------------------------------
-- OPEN / CLOSE / MINIMIZE
-------------------------------------------------
local function openGui()
    closeToken = closeToken + 1
    menuOpen = true
    mainGui.Enabled = true
    winScale.Scale = uiScale * 0.92
    win.GroupTransparency = 1
    TweenService:Create(winScale, TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
        {Scale = uiScale}):Play()
    TweenService:Create(win, TweenInfo.new(0.25), {GroupTransparency = 0}):Play()
    if UserInputService.GamepadEnabled and tostring(UserInputService.LastInputType):find("Gamepad") then
        task.delay(0.08, function()
            if menuOpen and focusPage then focusPage(activeTab) end
        end)
    end
end

local function closeGui()
    closeToken = closeToken + 1
    local my = closeToken
    menuOpen = false
    local sel = GuiService.SelectedObject
    if sel and sel:IsDescendantOf(mainGui) then GuiService.SelectedObject = nil end
    TweenService:Create(winScale, TweenInfo.new(0.18, Enum.EasingStyle.Sine, Enum.EasingDirection.In),
        {Scale = uiScale * 0.92}):Play()
    local t = TweenService:Create(win, TweenInfo.new(0.18), {GroupTransparency = 1})
    t.Completed:Connect(function()
        if my == closeToken and not menuOpen then mainGui.Enabled = false end
    end)
    t:Play()
end

local function toggleGui()
    if menuOpen then closeGui() else openGui() end
end

closeBtn.Activated:Connect(closeGui)
minBtn.Activated:Connect(function()
    minimized = not minimized
    if minimized then
        body.Visible = false
        TweenService:Create(win, TweenInfo.new(0.25, Enum.EasingStyle.Quart),
            {Size = UDim2.fromOffset(WIN_W, 52)}):Play()
    else
        TweenService:Create(win, TweenInfo.new(0.25, Enum.EasingStyle.Quart),
            {Size = UDim2.fromOffset(WIN_W, WIN_H)}):Play()
        task.delay(0.2, function() body.Visible = true end)
    end
end)

-- draggable window
do
    local dragging, dragStart, startPos = false, nil, nil
    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = win.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - dragStart
            win.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
                startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end))
end

-- floating open button (handy on mobile)
local openBtn = Instance.new("TextButton")
openBtn.Position = UDim2.new(0, 12, 0.5, -22)
openBtn.Size = UDim2.fromOffset(44, 44)
openBtn.BackgroundColor3 = C.panel
openBtn.Text = "K"
openBtn.Font = Enum.Font.GothamBold
openBtn.TextSize = 20
openBtn.AutoButtonColor = false
openBtn.Selectable = false
openBtn.Parent = overlayGui
Instance.new("UICorner", openBtn).CornerRadius = UDim.new(1, 0)
paint(openBtn, "TextColor3")
local openStroke = Instance.new("UIStroke", openBtn)
openStroke.Thickness = 2
paint(openStroke, "Color")
do
    local pressed, moved, startPt, startPos = false, false, nil, nil
    openBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            pressed, moved = true, false
            startPt = input.Position
            startPos = openBtn.Position
        end
    end)
    track(UserInputService.InputChanged:Connect(function(input)
        if pressed and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local d = input.Position - startPt
            if d.Magnitude > 8 then moved = true end
            if moved then
                openBtn.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
                    startPos.Y.Scale, startPos.Y.Offset + d.Y)
            end
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            pressed = false
        end
    end))
    openBtn.Activated:Connect(function()
        if moved then moved = false return end
        toggleGui()
    end)
end

-------------------------------------------------
-- TABS / PAGES
-------------------------------------------------
P.ball = createTab("Ball", "Ball TP and pulling the ball to you")
P.reach = createTab("Reach", "Arm extender for catching")
P.move = createTab("Movement", "Speed, boost and dive")
P.sticky = createTab("Auto Sticky", "Jump onto a player's head and ride it")
P.pull = createTab("Pull Vector", "Pulls you to a ball in the air")
P.settings = createTab("Settings", "Interface and utilities")
P.cfg = createTab("Configs", "Save and load your settings")

-- BALL

UI.section(P.ball, "Ball TP")
UI.toggle(P.ball, "Ball TP", "Eases the football into your hand when it is close", BALLTP_ENABLED,
    function(s) BALLTP_ENABLED = s end, "ballTp")
UI.section(P.ball, "Ball Hitbox")
UI.toggle(P.ball, "Catch Box", "A bigger catch area: any part of you inside the box pulls the football into your hand", HITBOX_ENABLED,
    function(s)
        HITBOX_ENABLED = s
        if not s then FX.resetHitbox() end
    end, "hitbox")
UI.slider(P.ball, "Box Size (studs)", 3, 40, hitboxSize, 0, function(v) hitboxSize = v end, "hitboxSize")
UI.toggle(P.ball, "Show Box", "Draws the box around the ball", HITBOX_SHOW,
    function(s) HITBOX_SHOW = s end, "hitboxShow")
UI.section(P.ball, "Ball Manipulation")
UI.toggle(P.ball, "Ball Manipulation", "Faster, flatter throws for balls you throw", BALLMOD_ENABLED,
    function(s) BALLMOD_ENABLED = s end, "ballMod")
UI.slider(P.ball, "Throw Speed (x)", 1, 3, throwBoost, 1, function(v) throwBoost = v end, "throwBoost")
UI.slider(P.ball, "Ball Float (%)", 0, 100, ballFloat, 0, function(v) ballFloat = v end, "ballFloat")

-- REACH
UI.section(P.reach, "Arm Extender")
UI.toggle(P.reach, "Arm Extender", "The football is pulled into your hand from up to Max Reach", ARM_ENABLED,
    function(s)
        ARM_ENABLED = s
        if not s then FX.resetArm() end
    end, "arm")
UI.toggle(P.reach, "Only While Holding Click", "Off: works by itself. On: only while you hold click / R2", ARM_NEED_CLICK,
    function(s) ARM_NEED_CLICK = s end, "armClick")
UI.slider(P.reach, "Max Reach (studs)", 2, 60, armReach, 0, function(v) armReach = v end, "armReach")
UI.info(P.reach, "Works by moving the football to your hand, the same way Ball TP does.", 40)

-- MOVEMENT
UI.section(P.move, "Speed")
UI.toggle(P.move, "Loop Speed", "Keeps your walk speed at the value below", SPEED_ENABLED,
    function(s)
        SPEED_ENABLED = s
        if not s then resetSpeed() end
    end, "speed")
UI.toggle(P.move, "CFrame Speed Mode", "Moves you with CFrame instead of WalkSpeed", CFRAME_SPEED,
    function(s)
        CFRAME_SPEED = s
        resetSpeed()
    end, "cframeSpeed")
UI.slider(P.move, "Speed", 1, 500, loopSpeed, 0, function(v) loopSpeed = v end, "speedValue")
UI.section(P.move, "Launch")
UI.toggle(P.move, "Boost (Head Launch)", "Launches you up when airborne on a player's head", BOOST_ENABLED,
    function(s)
        BOOST_ENABLED = s
        FX.resetBoost()
    end, "boost")
UI.slider(P.move, "Boost Strength (0 - 50)", 0, 50, boostStrength, 0, function(v) boostStrength = v end, "boostStrength")
UI.toggle(P.move, "Dive Boost", "Raises the game's dive power", DIVE_ENABLED,
    function(s)
        DIVE_ENABLED = s
        if s then FX.updateDive() else FX.resetDive() end
    end, "dive")
UI.slider(P.move, "Dive Strength (0 - 50)", 0, 50, diveStrength, 0, function(v)
    diveStrength = v
    FX.updateDive()
end, "diveStrength")
UI.section(P.move, "Gravity")
UI.toggle(P.move, "Gravity", "Only you: lower = floaty high jumps, higher = heavy fast falls", GRAVITY_ENABLED,
    function(s)
        GRAVITY_ENABLED = s
        if not s then FX.resetGravity() end
    end, "gravity")
UI.slider(P.move, "Gravity (% of normal)", 10, 200, gravityPct, 0, function(v) gravityPct = v end, "gravityPct")

-- AUTO STICKY
UI.section(P.sticky, "Auto Sticky")
UI.toggle(P.sticky, "Auto Sticky", "Jump near a player to land on their head", STICKY_ENABLED,
    function(s)
        STICKY_ENABLED = s
        FX.stickyOn(s)
    end, "sticky")
UI.slider(P.sticky, "Pull Strength", 0, 100, stickyPull, 0, function(v) stickyPull = v end, "stickyPull")
UI.slider(P.sticky, "Stickiness", 0, 100, stickyStickiness, 0, function(v) stickyStickiness = v end, "stickyStick")

-- PULL VECTOR
UI.section(P.pull, "Vector Pull")
UI.toggle(P.pull, "Vector Pull", "Pulls YOU to the ball", PULL_ENABLED,
    function(s) PULL_ENABLED = s end, "pull")
UI.toggle(P.pull, "Always On", "No hold input needed", PULL_ALWAYS,
    function(s) PULL_ALWAYS = s end, "pullAlways")
UI.toggle(P.pull, "Hold LMB / R2 To Pull", "Pull while you hold click", PULL_CLICK,
    function(s) PULL_CLICK = s end, "pullClick")
UI.toggle(P.pull, "Air Balls Only", "Ignore balls on the ground", PULL_AIR,
    function(s) PULL_AIR = s end, "pullAir")
UI.section(P.pull, "Tuning")
UI.slider(P.pull, "Smoothness", MIN_SMOOTHNESS, MAX_SMOOTHNESS, magnetSmoothness, 3, function(v) magnetSmoothness = v end, "pullSmooth")
UI.slider(P.pull, "Ball Snap", MIN_SNAP, MAX_SNAP, snapSpeed, 2, function(v) snapSpeed = v end, "pullSnap")
UI.slider(P.pull, "Max Radius (studs)", MIN_RADIUS, MAX_RADIUS, pullRadius, 0, function(v) pullRadius = v end, "pullRadius")
UI.slider(P.pull, "Lead (prediction)", 0, 40, pullLead, 0, function(v) pullLead = v end, "pullLead")

-- SETTINGS
UI.section(P.settings, "Interface")
UI.slider(P.settings, "UI Scale", 0.5, 1.5, uiScale, 2, function(v)
    uiScale = v
    winScale.Scale = v
end, "uiScale")
UI.toggle(P.settings, "Notifications", "Pop-ups when you toggle things", NOTIFY_ENABLED,
    function(s) NOTIFY_ENABLED = s end, "notify")
UI.toggle(P.settings, "On-Screen HUD", "Active features list in the corner", HUD_ENABLED,
    function(s) HUD_ENABLED = s end, "hud")
UI.section(P.settings, "Utility")
UI.toggle(P.settings, "Anti AFK", "Stops the idle kick", ANTIAFK_ENABLED,
    function(s) ANTIAFK_ENABLED = s end, "antiAfk")
UI.button(P.settings, "Reset All Settings", "Puts every slider and toggle back to its default", function()
    for id, v in pairs(defaultsSnapshot) do
        local r = registry[id]
        if r then pcall(r.set, v) end
    end
    toast("All settings reset", "warn")
end, "Reset", "resetAll")
UI.info(P.settings, "Executor support: touch events "
    .. (type(firetouchinterest) == "function" and "yes" or "NO (Ball TP and Arm Extender need it)")
    .. "  |  clipboard " .. (type(setclipboard) == "function" and "yes" or "no")
    .. "  |  saving " .. (type(writefile) == "function" and "yes" or "no"), 52)
UI.button(P.settings, "FPS Boost", "Lowers graphics quality", fpsBoost, "Boost", "fps")
UI.button(P.settings, "Rejoin Server", "Teleports you back into this server", function()
    toast("Rejoining", "warn")
    pcall(function()
        local TS = game:GetService("TeleportService")
        if #Players:GetPlayers() <= 1 then
            LocalPlayer:Kick("Rejoining")
            task.wait()
            TS:Teleport(game.PlaceId, LocalPlayer)
        else
            TS:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
        end
    end)
end, "Rejoin", "rejoin")
UI.info(P.settings, "PC: Right Shift or the K button; click the key chip on a toggle to bind it (Esc clears). Controller: D-Pad Left or Select opens it; stick or D-Pad moves, A presses, D-Pad left/right changes a slider, L1/R1 switch tabs, B closes.", 76)

-------------------------------------------------
-- UNLOAD
-------------------------------------------------
local function unload()
    alive = false
    SPEED_ENABLED = false
    ARM_ENABLED = false
    STICKY_ENABLED = false
    BOOST_ENABLED = false
    BALLTP_ENABLED = false
    BALLMOD_ENABLED = false
    HITBOX_ENABLED = false
    GRAVITY_ENABLED = false
    clickDown = false
    for _, c in ipairs(conns) do
        pcall(function() c:Disconnect() end)
    end
    conns = {}
    pcall(FX.resetArm)
    pcall(FX.stickyOn, false)
    pcall(FX.resetBallTp)
    pcall(FX.resetHitbox)
    pcall(FX.resetGravity)
    pcall(FX.unhook)
    pcall(FX.resetDive)
    DIVE_ENABLED = false
    pcall(resetSpeed)
    pcall(function() mainGui:Destroy() end)
    pcall(function() overlayGui:Destroy() end)
    env.KashyyHubUnload = nil
end
env.KashyyHubUnload = unload

UI.button(P.settings, "Unload Hub", "Removes the hub completely", unload, "Unload", "panic")

-------------------------------------------------
-- CONFIGS
-------------------------------------------------
registry.ballTpReach = {
    get = function() return ballTpReach end,
    set = function(v) v = tonumber(v) if v then ballTpReach = math.clamp(v, 3, 40) end end,
}
registry.ballTpStrength = {
    get = function() return ballTpStrength end,
    set = function(v) v = tonumber(v) if v then ballTpStrength = math.clamp(v, 1, 100) end end,
}

local CFG = {}
do
    local CONFIG_DIR = "KashyyHub"
    local hasFS = type(writefile) == "function" and type(readfile) == "function"
        and type(isfolder) == "function" and type(makefolder) == "function"
        and type(listfiles) == "function" and type(isfile) == "function"
    local memConfigs = {}
    local memAutoload = nil

    local function configPath(name) return CONFIG_DIR .. "/" .. name .. ".json" end

    local function ensureDir()
        if hasFS and not isfolder(CONFIG_DIR) then pcall(makefolder, CONFIG_DIR) end
    end

    local function sanitize(name)
        name = tostring(name or ""):gsub("[^%w _%-]", "")
        name = name:gsub("^%s+", "")
        name = name:gsub("%s+$", "")
        name = name:sub(1, 32)
        if name == "" then name = "default" end
        return name
    end

    local function collectConfig()
        local data = {values = {}}
        for id, r in pairs(registry) do data.values[id] = r.get() end
        return data
    end

    local function applyConfig(data)
        for id, v in pairs(data.values or {}) do
            local r = registry[id]
            if r then pcall(r.set, v) end
        end
    end

    local function listConfigs()
        local names = {}
        if hasFS then
            ensureDir()
            local ok, files = pcall(listfiles, CONFIG_DIR)
            if ok and type(files) == "table" then
                for _, f in ipairs(files) do
                    local n = tostring(f):match("([^/\\]+)%.json$")
                    if n then table.insert(names, n) end
                end
            end
        else
            for n in pairs(memConfigs) do table.insert(names, n) end
        end
        table.sort(names)
        return names
    end

    local function getAutoload()
        if hasFS then
            local p = CONFIG_DIR .. "/_autoload.txt"
            local ok, exists = pcall(isfile, p)
            if ok and exists then
                local ok2, content = pcall(readfile, p)
                if ok2 and content and content ~= "" then return sanitize(content) end
            end
            return nil
        end
        return memAutoload
    end

    local function setAutoload(name)
        if hasFS then
            ensureDir()
            local p = CONFIG_DIR .. "/_autoload.txt"
            if name then
                pcall(writefile, p, name)
            elseif type(delfile) == "function" then
                pcall(delfile, p)
            else
                pcall(writefile, p, "")
            end
        else
            memAutoload = name
        end
    end

    local refreshList

    local function saveConfig(name)
        local ok, json = pcall(function() return HttpService:JSONEncode(collectConfig()) end)
        if not ok then toast("Couldn't save config", "bad") return false end
        if hasFS then
            ensureDir()
            if not pcall(writefile, configPath(name), json) then
                toast("Couldn't write config file", "bad")
                return false
            end
        else
            memConfigs[name] = json
        end
        toast("Saved config: " .. name, "good")
        refreshList()
        return true
    end

    local function loadConfig(name, silent)
        local json
        if hasFS then
            local okE, exists = pcall(isfile, configPath(name))
            if okE and exists then
                local okR, res = pcall(readfile, configPath(name))
                if okR then json = res end
            end
        else
            json = memConfigs[name]
        end
        if not json then
            if not silent then toast("Config not found: " .. name, "bad") end
            return false
        end
        local ok, data = pcall(function() return HttpService:JSONDecode(json) end)
        if not ok or type(data) ~= "table" then
            if not silent then toast("Config file is corrupted", "bad") end
            return false
        end
        applyConfig(data)
        if not silent then toast("Loaded config: " .. name, "good") end
        return true
    end

    local function deleteConfig(name)
        if hasFS then
            if type(delfile) ~= "function" then
                toast("Your executor can't delete files", "warn")
                return
            end
            pcall(delfile, configPath(name))
        else
            memConfigs[name] = nil
        end
        if getAutoload() == name then setAutoload(nil) end
        toast("Deleted config: " .. name, "warn")
        refreshList()
    end

    UI.info(P.cfg, hasFS and ("Saved in your executor workspace folder: " .. CONFIG_DIR .. "/")
        or "Your executor can't save files, so configs only last until you rejoin.", 40)

    local cfgName = "default"
    local cfgBox
    cfgBox = UI.input(P.cfg, "Config Name", cfgName, function(text)
        cfgName = sanitize(text)
        cfgBox.Text = cfgName
    end, nil, "name")

    -- presets: values only, your toggles stay exactly as they are
    local PRESETS = {
        Legit = {ballTpReach = 12, ballTpStrength = 35, hitboxSize = 6, armReach = 10, throwBoost = 1.15,
            ballFloat = 15, stickyPull = 35, stickyStick = 60, gravityPct = 85},
        Blatant = {ballTpReach = 40, ballTpStrength = 100, hitboxSize = 20, armReach = 50, throwBoost = 2,
            ballFloat = 70, stickyPull = 100, stickyStick = 100, gravityPct = 35},
    }
    local function applyPreset(name)
        for id, v in pairs(PRESETS[name]) do
            local r = registry[id]
            if r then pcall(r.set, v) end
        end
        toast(name .. " preset loaded", "good")
    end
    UI.section(P.cfg, "Presets")
    UI.button(P.cfg, "Legit Preset", "Low, hard-to-notice values (toggles stay as they are)", function() applyPreset("Legit") end, "Load")
    UI.button(P.cfg, "Blatant Preset", "Maximum-strength values (toggles stay as they are)", function() applyPreset("Blatant") end, "Load")

    UI.section(P.cfg, "Actions")
    UI.button(P.cfg, "Save Config", nil, function() saveConfig(cfgName) end, "Save")
    UI.button(P.cfg, "Load Config", nil, function() loadConfig(cfgName) end, "Load")
    UI.button(P.cfg, "Delete Config", nil, function() deleteConfig(cfgName) end, "Delete")
    UI.button(P.cfg, "Auto-Load On Start", "Loads the named config every time", function()
        if getAutoload() == cfgName then
            setAutoload(nil)
            toast("Auto-load cleared", "warn")
        else
            setAutoload(cfgName)
            toast("Auto-load: " .. cfgName, "good")
        end
        refreshList()
    end, "Toggle")
    UI.button(P.cfg, "Copy Config", "Copies the current settings as text", function()
        if type(setclipboard) ~= "function" then
            toast("Your executor can't use the clipboard", "warn")
            return
        end
        local ok, json = pcall(function() return HttpService:JSONEncode(collectConfig()) end)
        if ok then
            pcall(setclipboard, json)
            toast("Config copied to clipboard", "good")
        end
    end, "Copy")

    UI.section(P.cfg, "Saved configs")
    local listHolder = Instance.new("Frame")
    listHolder.Size = UDim2.new(1, 0, 0, 0)
    listHolder.AutomaticSize = Enum.AutomaticSize.Y
    listHolder.BackgroundTransparency = 1
    listHolder.LayoutOrder = nextOrder()
    listHolder.Parent = P.cfg
    local holderLayout = Instance.new("UIListLayout", listHolder)
    holderLayout.Padding = UDim.new(0, 6)
    holderLayout.SortOrder = Enum.SortOrder.LayoutOrder

    refreshList = function()
        for _, child in ipairs(listHolder:GetChildren()) do
            if child:IsA("Frame") then child:Destroy() end
        end
        local names = listConfigs()
        local auto = getAutoload()
        if #names == 0 then
            local row = newRow(listHolder, 36)
            local lab = Instance.new("TextLabel")
            lab.Position = UDim2.fromOffset(14, 0)
            lab.Size = UDim2.new(1, -28, 1, 0)
            lab.BackgroundTransparency = 1
            lab.Text = "No saved configs yet"
            lab.TextColor3 = C.sub
            lab.Font = Enum.Font.Gotham
            lab.TextSize = 12
            lab.TextXAlignment = Enum.TextXAlignment.Left
            lab.Parent = row
            return
        end
        for i, n in ipairs(names) do
            local row = newRow(listHolder, 38)
            row.LayoutOrder = i
            makeLabels(row, n .. (n == auto and "   (auto-load)" or ""), nil, 90)
            local btn = Instance.new("TextButton")
            btn.AnchorPoint = Vector2.new(1, 0.5)
            btn.Position = UDim2.new(1, -12, 0.5, 0)
            btn.Size = UDim2.fromOffset(64, 24)
            btn.BackgroundColor3 = C.hover
            btn.Text = "Load"
            btn.TextColor3 = C.text
            btn.Font = Enum.Font.GothamBold
            btn.TextSize = 12
            btn.AutoButtonColor = false
            btn.Parent = row
            Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
            addHover(btn, C.hover, C.off)
            btn.Activated:Connect(function()
                cfgName = n
                cfgBox.Text = n
                loadConfig(n)
            end)
        end
        skinSelection(listHolder)
    end

    refreshList()
    skinSelection(win)
    selectTab("Ball")

    -- auto-load config on start (runs once everything above exists)
    function CFG.start()
        for id, r in pairs(registry) do defaultsSnapshot[id] = r.get() end
        local autoName = getAutoload()
        if autoName and loadConfig(autoName, true) then
            cfgName = autoName
            cfgBox.Text = autoName
            toast("Kashyy Hub loaded - config: " .. autoName, "good")
        else
            toast("Kashyy Hub loaded - press Right Shift", "good")
        end
    end
end

-------------------------------------------------
-- LIVE STATUS + HUD
-------------------------------------------------
track(RunService.RenderStepped:Connect(function(dt)
    HUD.fps = HUD.fps * 0.92 + (1 / math.max(dt, 0.001)) * 0.08
end))

local function getPing()
    local ok, v = pcall(function()
        return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    end)
    if ok and v then return math.floor(v) end
    return 0
end

task.spawn(function()
    while alive do
        task.wait(0.25)
        pcall(function()
            local fpsText = math.floor(HUD.fps + 0.5) .. " fps  |  " .. getPing() .. " ms"
            HUD.stat.Text = fpsText

            local running = {
                ["Ball"] = BALLTP_ENABLED or HITBOX_ENABLED or BALLMOD_ENABLED,
                ["Reach"] = ARM_ENABLED,
                ["Movement"] = SPEED_ENABLED or BOOST_ENABLED or DIVE_ENABLED or GRAVITY_ENABLED,
                ["Auto Sticky"] = STICKY_ENABLED,
                ["Pull Vector"] = PULL_ENABLED and (PULL_ALWAYS or PULL_CLICK),
            }
            for tabName, t in pairs(tabs) do
                if t.dot then t.dot.Visible = running[tabName] == true end
            end

            if HUD_ENABLED then
                local dot = "+ "
                local lines = {}
                local function add(t) table.insert(lines, dot .. t) end
                if STICKY_ENABLED then add("Auto Sticky" .. (FX.stickyLocked() and "  (locked)" or "")) end
                if BALLTP_ENABLED then add("Ball TP") end
                if HITBOX_ENABLED then add("Catch Box " .. hitboxSize) end
                if BALLMOD_ENABLED then add("Ball Manipulation") end
                if ARM_ENABLED then add("Arm Extender") end
                if BOOST_ENABLED then add("Boost " .. boostStrength) end
                if DIVE_ENABLED then add("Dive Boost " .. diveStrength) end
                if PULL_ENABLED and (PULL_ALWAYS or PULL_CLICK) then
                    add("Vector Pull" .. (PULL_ALWAYS and "  (always)" or ""))
                end
                if SPEED_ENABLED then add("Speed " .. loopSpeed) end
                if GRAVITY_ENABLED then add("Gravity " .. gravityPct .. "%") end

                HUD.sub.Text = fpsText
                HUD.sub.Visible = SHOW_FPS
                if #lines > 0 then
                    HUD.lines.Text = table.concat(lines, "\n")
                    HUD.lines.Visible = true
                else
                    HUD.lines.Visible = false
                end
                HUD.frame.Visible = (#lines > 0) or SHOW_FPS
            else
                HUD.frame.Visible = false
            end
        end)
    end
end)

-------------------------------------------------
-- INPUT
-------------------------------------------------
-- controller: tab switching and focus
focusPage = function(name)
    local t = tabs[name]
    if not t or not UserInputService.GamepadEnabled then return end
    for _, d in ipairs(t.page:GetDescendants()) do
        if d:IsA("GuiButton") and d.Selectable and d.Visible then
            GuiService.SelectedObject = d
            return
        end
    end
end

local function cycleTab(dir)
    local idx = 1
    for i, n in ipairs(tabOrder) do
        if n == activeTab then idx = i end
    end
    idx = ((idx - 1 + dir) % #tabOrder) + 1
    selectTab(tabOrder[idx])
    focusPage(tabOrder[idx])
end

local function overOpenBtn()
    local p = UserInputService:GetMouseLocation()
    local a, sz = openBtn.AbsolutePosition, openBtn.AbsoluteSize
    return openBtn.Visible and p.X >= a.X and p.X <= a.X + sz.X and p.Y >= a.Y and p.Y <= a.Y + sz.Y
end

track(UserInputService.InputBegan:Connect(function(input, gp)
    local kc = input.KeyCode

    -- rebinding: the next key or controller button becomes the bind (Esc clears it)
    if listening then
        local isKey = input.UserInputType == Enum.UserInputType.Keyboard
            or tostring(input.UserInputType):find("Gamepad")
        if isKey and kc ~= Enum.KeyCode.Unknown then
            if kc == Enum.KeyCode.RightShift or kc == Enum.KeyCode.ButtonSelect or kc == Enum.KeyCode.DPadLeft then
                toast("That button opens the menu", "bad")
                return
            end
            local l = listening
            listening = nil
            l.key = (kc ~= Enum.KeyCode.Escape) and kc or nil
            l.chip.Text = keyText(l.key)
            l.chip.TextColor3 = C.sub
        end
        return
    end

    if not UserInputService:GetFocusedTextBox() then
        if kc == Enum.KeyCode.RightShift or kc == Enum.KeyCode.ButtonSelect then
            toggleGui()
            return
        end
        -- inside the menu the D-Pad moves the selection, so it only opens the menu from the game
        if kc == Enum.KeyCode.DPadLeft and not menuOpen then
            openGui()
            return
        end
        if menuOpen and kc == Enum.KeyCode.ButtonB then
            closeGui()
            return
        end
        if menuOpen and (kc == Enum.KeyCode.ButtonL1 or kc == Enum.KeyCode.ButtonR1) then
            cycleTab(kc == Enum.KeyCode.ButtonR1 and 1 or -1)
            return
        end
    end

    -- your own keybinds (Auto Sticky on/off)
    if kc ~= Enum.KeyCode.Unknown and not UserInputService:GetFocusedTextBox() then
        for _, b in ipairs(binds) do
            if b.key and kc == b.key then
                b.action()
                return
            end
        end
    end

    -- R2 counts even when the game already used it (controller catches are usually bound by the game)
    if kc == Enum.KeyCode.ButtonR2 and not menuOpen then
        clickDown = true
        return
    end
    -- left click counts even when the game already used it (catches are usually bound by the game),
    -- but not when you are pressing the K button
    if input.UserInputType == Enum.UserInputType.MouseButton1 and not menuOpen and not overOpenBtn() then
        clickDown = true
        return
    end
    if gp then return end
end))

track(UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.KeyCode == Enum.KeyCode.ButtonR2 then
        clickDown = false
    end
end))

CFG.start()
