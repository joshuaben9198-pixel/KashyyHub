--[[
    Kashyy Hub - Universe Football
    Menu: Right Shift (keyboard) / D-Pad Left (controller) / K button on the left of the screen.
    No keybinds for features. Configs tab: save / load / delete settings, plus auto-load on start.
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
-- Ball TP: pulls the ball into your hand (also out of other players' hands)
local BALLTP_ENABLED = false
local ballTpReach = 20       -- studs
local ballTpStrength = 70    -- 1 - 100
local BALLTP_AIR = false     -- only when the ball is in the air

-- Pull Ball In: gently steers the BALL toward you
local BALLPULL_ENABLED = false
local ballPullRange = 20     -- studs
local ballPullStrength = 30  -- 1 - 100

-- Arm extender (ported from Freezy Hub): stretches your arm to the ball while you hold click
local ARM_ENABLED = false
local armReach = 25          -- how far away the ball can be and still be reached (studs)
local armExtension = 2       -- how far the arm stretches (only when Arm Visual is on)
local ARM_VISUAL = true      -- off: your arm stays normal, the reach still works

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

-- Auto sticky (jump onto a player's head and stay on it)
local STICKY_ENABLED = false
local stickyPull = 50          -- 0 - 100
local stickyStickiness = 100   -- 0 - 100
local stickyRadius = 10        -- studs
local STICKY_LEGIT = false         -- smooth, speed-capped, aims where you're heading
local stickyCone = 140             -- degrees in front of you that it will aim at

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

local function setAccent(c)
    accent = c
    for _, fn in ipairs(accentHooks) do
        pcall(fn, c)
    end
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
local function heldBallOf(char)
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BasePart") then
            local n = d.Name:lower()
            if n == "football" or n == "footballmain" or n == "pigskin" or toolBallHandle(d) then
                return d
            end
        end
    end
    return nil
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
            elseif not cachedBall and os.clock() - lastDeep > 4 then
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
-- BALL TP
-- Any football within Reach (loose OR in another player's hands) is pulled
-- straight into your hand. Strength = how fast it flies in.
-------------------------------------------------
local lastAssistTouch = 0
local tpBall, tpSavedCollide = nil, nil

local function tpRestore()
    if tpBall and tpSavedCollide ~= nil then
        pcall(function() tpBall.CanCollide = tpSavedCollide end)
    end
    tpBall, tpSavedCollide = nil, nil
end

track(RunService.Heartbeat:Connect(guarded("ballTp", function(dt)
    if not BALLTP_ENABLED then
        if tpBall then tpRestore() end
        return
    end

    local char, hrp, hum = LocalPlayer.Character, getHRP(), getHumanoid()
    if not char or not hrp or not hum or hum.Health <= 0 then tpRestore() return end

    local ball = getAnyBall()
    if not ball or not ball.Parent or ball:IsDescendantOf(char) then tpRestore() return end

    local hand = char:FindFirstChild("RightHand") or char:FindFirstChild("Right Arm") or hrp
    local target = hand.Position + hrp.CFrame.LookVector * 0.6
    local offset = target - ball.Position
    local dist = offset.Magnitude
    if dist > ballTpReach then tpRestore() return end

    local held = isHeld(ball)
    if BALLTP_AIR and not held and not isBallInAir(ball) then tpRestore() return end

    if tpBall ~= ball then
        tpRestore()
        tpBall = ball
        pcall(function() tpSavedCollide = ball.CanCollide end)
    end
    pcall(function()
        ball.CanCollide = false
        if ball.Anchored then ball.Anchored = false end
    end)

    local speed = 80 + ballTpStrength * 4           -- 84 .. 480 studs per second
    local step = dist <= 3 and dist or math.min(dist, speed * dt)
    local newPos = dist > 0.001 and (ball.Position + offset.Unit * step) or ball.Position
    pcall(function()
        ball.CFrame = CFrame.new(newPos) * (ball.CFrame - ball.CFrame.Position)
        ball.AssemblyLinearVelocity = Vector3.zero
        ball.AssemblyAngularVelocity = Vector3.zero
    end)

    local now = os.clock()
    if dist <= 12 and now - lastAssistTouch > 0.05 then
        lastAssistTouch = now
        touchBall(ball)
    end
end)))

-------------------------------------------------
-- PULL BALL IN: gently steers the BALL toward you
-- (only has an effect if the game lets your client move the ball)
-------------------------------------------------
local lastPullTouch = 0
track(RunService.Heartbeat:Connect(guarded("ballPull", function(dt)
    if not BALLPULL_ENABLED then return end

    local hrp, ball = getHRP(), getFootball()
    if not hrp or not ball then return end

    local dist = (ball.Position - hrp.Position).Magnitude
    if dist > ballPullRange or dist < 1.5 then return end

    local now = os.clock()
    if dist <= 8 and now - lastPullTouch > 0.1 then
        lastPullTouch = now
        touchBall(ball)
    end

    local s = math.clamp(ballPullStrength, 1, 100) / 100
    local target = hrp.Position + hrp.CFrame.LookVector * 2.5 + Vector3.new(0, 1, 0)
    local desired = (target - ball.Position) * (3 + s * 12)
    if desired.Magnitude > 45 then desired = desired.Unit * 45 end

    local alpha = 1 - math.exp(-(1 + s * 14) * dt)
    local vel = ball.AssemblyLinearVelocity
    ball.AssemblyLinearVelocity = vel:Lerp(desired, alpha * (0.25 + 0.75 * s))
end)))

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
-------------------------------------------------
track(RunService.Heartbeat:Connect(guarded("speed", function(dt)
    if not SPEED_ENABLED then return end
    local hum = getHumanoid()
    local hrp = getHRP()
    if not hum or not hrp then return end

    if CFRAME_SPEED then
        local dir = hum.MoveDirection
        if dir.Magnitude > 0 then
            hrp.CFrame = hrp.CFrame + dir * (loopSpeed * dt)
        end
    elseif hum.WalkSpeed ~= loopSpeed then
        hum.WalkSpeed = loopSpeed
    end
end)))

local function resetSpeed()
    local hum = getHumanoid()
    if hum then hum.WalkSpeed = DEFAULT_SPEED end
end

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

-- runs a feature block; if it errors, the rest of the hub still loads and you get a warning
local function section(name, fn)
    local ok, err = pcall(fn)
    if not ok then
        warn("[Kashyy Hub] section '" .. name .. "' failed to load: " .. tostring(err))
    end
end

-------------------------------------------------
-- ARM EXTENDER (ported from Freezy Hub)
-- Hold click / R2: stretches your right shoulder toward the ball.
-------------------------------------------------
section("arm", function()
    -- The stretch is applied ON TOP of whatever the game does to the shoulder, so the game's own
    -- arm aiming keeps working. Nothing is forced back to an old value.
    local shoulderPart = nil
    local baseC0, appliedC0 = nil, nil
    local lastArmTouch = 0

    local function findShoulder(char)
        local sh = char:FindFirstChild("Right Shoulder", true) or char:FindFirstChild("RightShoulder", true)
        if sh and sh:IsA("Motor6D") then return sh end
        return nil
    end

    local function forget()
        shoulderPart, baseC0, appliedC0 = nil, nil, nil
    end

    function FX.resetArm()
        if shoulderPart and baseC0 and appliedC0 then
            pcall(function()
                if shoulderPart.C0 == appliedC0 then shoulderPart.C0 = baseC0 end
            end)
        end
        forget()
    end

    track(RunService.RenderStepped:Connect(guarded("arm", function()
        local char = LocalPlayer.Character
        local shoulder = char and findShoulder(char)

        if shoulder ~= shoulderPart then
            FX.resetArm()
            shoulderPart = shoulder
        end
        if not shoulder then return end

        local current = shoulder.C0
        -- did the game change the shoulder since we last touched it?
        local untouched = appliedC0 ~= nil and current == appliedC0
        local base = untouched and baseC0 or current
        if not untouched then appliedC0 = nil end

        local hrp = char:FindFirstChild("HumanoidRootPart")
        local football = ARM_ENABLED and clickDown and getFootball() or nil
        local target = base

        if football and hrp then
            local direction = football.Position - hrp.Position
            local distance = direction.Magnitude
            if distance <= armReach and distance > 0.001 then
                -- the reach itself: your hands count as touching the ball from this far away
                local now = os.clock()
                if now - lastArmTouch > 0.05 then
                    lastArmTouch = now
                    touchBall(football)
                end
                -- the visible stretch is optional (Arm Visual)
                if ARM_VISUAL then
                    local localDirection = hrp.CFrame:VectorToObjectSpace(direction.Unit)
                    target = base * CFrame.new(
                        localDirection.X * armExtension,
                        localDirection.Y * armExtension,
                        localDirection.Z * armExtension
                    )
                end
            end
        end

        if target == base then
            -- nothing to stretch: ease back, then step out of the way completely
            if appliedC0 then
                local eased = current:Lerp(base, 0.5)
                shoulder.C0 = eased
                appliedC0 = eased
                baseC0 = base
                if (eased.Position - base.Position).Magnitude < 0.01 then
                    shoulder.C0 = base
                    appliedC0, baseC0 = nil, nil
                end
            else
                baseC0 = nil
            end
            return
        end

        local nextC0 = current:Lerp(target, 0.5)
        shoulder.C0 = nextC0
        appliedC0 = nextC0
        baseC0 = base
    end)))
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
-- AUTO STICKY
-- Jump near another player: you steer onto their head, then ride it
-- until you move or jump off.
--   Pull        how hard you're steered toward the head in the air
--   Stickiness  how tightly you stay centred on the head
--   Legit Mode  human-like: short reaction delay, eased-in pull, speed and
--               acceleration capped to normal air control, only aims at
--               heads you are facing or moving toward, one target per jump,
--               tiny natural drift, and never teleports you (velocity only)
-------------------------------------------------
section("sticky", function()
    local armed, armedAt, pullAt, landedAt = false, 0, 0, 0
    local holdHead, holdOffset = nil, Vector3.zero
    local pullTarget, targetVel = nil, Vector3.zero
    local ignoreHead, ignoreUntil = nil, 0
    local lastJumpReq, lastRelease = 0, 0
    local airSince = 0
    local noiseSeed = math.random() * 100

    -- other players' velocity is unreliable on your client, so measure it from their movement
    local samples = {}
    local function headVel(head)
        local now = os.clock()
        local pos = head.Position
        local sm = samples[head]
        if not sm then
            samples[head] = {pos = pos, t = now, vel = Vector3.zero}
            return Vector3.zero
        end
        local dtm = now - sm.t
        if dtm > 0.008 then
            local v = (pos - sm.pos) / dtm
            if v.Magnitude > 400 then v = sm.vel end -- teleport
            sm.vel = sm.vel:Lerp(v, 0.5)
            sm.pos, sm.t = pos, now
        end
        return flat(sm.vel)
    end

    local MAX_BELOW, MAX_ABOVE = 5, 6
    local MAX_PULL_HEIGHT = 10
    local MAX_PULL_SPEED = 160       -- non-legit cap (rockets and fast runners)
    local MAX_HEAD_OFFSET = 0.75
    local RELEASE_COOLDOWN = 0.45
    local ARM_WINDOW = 3.5           -- how long one jump stays armed
    local LATCH_GRACE = 0.12         -- landing detection grace period

    local function legLength(hum, hrp)
        local len = hrp.Size.Y / 2 + hum.HipHeight
        if hum.RigType == Enum.HumanoidRigType.R6 then len = len + 2 end
        return len
    end

    local function eachHead(fn)
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer then
                local ch = plr.Character
                local head = ch and ch:FindFirstChild("Head")
                local h = ch and ch:FindFirstChildOfClass("Humanoid")
                if head and head:IsA("BasePart") and h and h.Health > 0 then
                    fn(head)
                end
            end
        end
    end

    -- is the point in front of where you are facing / moving?
    local function inCone(hrp, pos)
        if stickyCone >= 359 then return true end
        local to = flat(pos - hrp.Position)
        if to.Magnitude < 2.5 then return true end

        local vel = flat(hrp.AssemblyLinearVelocity)
        local facing = vel.Magnitude > 3 and vel or flat(hrp.CFrame.LookVector)
        if facing.Magnitude < 0.01 then return true end

        return facing.Unit:Dot(to.Unit) >= math.cos(math.rad(stickyCone / 2))
    end

    local function validTarget(head, hrp)
        if not head or not head.Parent then return false end
        local hh = head.Parent:FindFirstChildOfClass("Humanoid")
        if not hh or hh.Health <= 0 then return false end
        local d = (flat(head.Position) - flat(hrp.Position)).Magnitude
        local dy = head.Position.Y - hrp.Position.Y
        return d <= stickyRadius * 1.4 and dy >= -MAX_BELOW and dy <= MAX_ABOVE
    end

    -- locks onto one head per jump so it never flips between players
    local function pickTarget(hrp)
        if pullTarget and validTarget(pullTarget, hrp) then
            return pullTarget
        end

        local now = os.clock()
        local best, bestDist = nil, math.huge
        eachHead(function(head)
            if head == ignoreHead and now < ignoreUntil then return end
            local d = (flat(head.Position) - flat(hrp.Position)).Magnitude
            local dy = head.Position.Y - hrp.Position.Y
            if d > stickyRadius or dy < -MAX_BELOW or dy > MAX_ABOVE then return end
            if STICKY_LEGIT and not inCone(hrp, head.Position) then return end
            if d < bestDist then best, bestDist = head, d end
        end)

        pullTarget = best
        if best then targetVel = headVel(best) end
        return best
    end

    local function headUnderFeet(hum, hrp)
        local feetY = hrp.Position.Y - legLength(hum, hrp)
        local best, bestDist = nil, 3
        eachHead(function(head)
            local d = (flat(head.Position) - flat(hrp.Position)).Magnitude
            local gap = feetY - (head.Position.Y + head.Size.Y / 2)
            if d <= bestDist and gap >= -1.5 and gap <= 3 then
                best, bestDist = head, d
            end
        end)
        return best
    end

    local function clearState()
        holdHead = nil
        holdOffset = Vector3.zero
        pullTarget = nil
        armed = false
        landedAt = 0
        airSince = 0
    end

    local function releaseStick()
        clearState()
        lastRelease = os.clock()
    end

    function FX.stickyLocked()
        return holdHead ~= nil
    end

    -- in the air: steer toward the target's head
    local function updatePull(hum, hrp, dt, now)
        local p = math.clamp(stickyPull / 100, 0, 1)
        if p <= 0 then return end

        local head = pickTarget(hrp)
        if not head then return end

        local pos = hrp.Position
        local standY = head.Position.Y + head.Size.Y / 2 + legLength(hum, hrp)
        local dy = standY - pos.Y
        if dy > MAX_PULL_HEIGHT then return end

        local vel = hrp.AssemblyLinearVelocity
        local g = Workspace.Gravity
        local vy = vel.Y

        -- time until you are at head height
        local disc = vy * vy - 2 * g * dy
        -- legit: don't magnetise toward heads you can't actually reach
        if STICKY_LEGIT and disc < 0 and dy > 1.5 then return end

        local t
        if disc >= 0 then
            t = (vy + math.sqrt(disc)) / g
        else
            t = math.max(vy / g, 0) + 0.1
        end
        t = math.max(t * (1 - 0.6 * p), 0.06)

        -- smoothed target velocity (replicated velocity is noisy)
        targetVel = targetVel:Lerp(headVel(head), 0.6)

        local aim = flat(head.Position) + targetVel * t
        local err = aim - flat(pos)
        local cur = flat(vel)

        local needed
        if err.Magnitude < 2.2 then
            -- close in: match the target's motion and ease the last stretch
            needed = targetVel + err * 6
        else
            needed = err / t
        end

        if STICKY_LEGIT then
            -- slow organic drift so the path isn't a perfect line
            local n = math.noise(now * 2.5, noiseSeed, 0)
            local perp = Vector3.new(-needed.Z, 0, needed.X)
            if perp.Magnitude > 0.01 then
                needed = needed + perp.Unit * (n * 1.6)
            end

            -- never faster than normal air control (plus what you already carry)
            local base = math.max(hum.WalkSpeed, 16)
            local cap = math.max(base * (1 + 0.7 * p), cur.Magnitude, targetVel.Magnitude * 1.25 + 8)
            if needed.Magnitude > cap then needed = needed.Unit * cap end

            -- eased-in, acceleration limited (no snapping)
            local ramp = math.clamp((now - pullAt) / 0.1, 0, 1)
            local delta = needed - cur
            local maxDv = (110 + 260 * p) * ramp * dt
            if delta.Magnitude > maxDv then delta = delta.Unit * maxDv end
            local nv = cur + delta
            hrp.AssemblyLinearVelocity = Vector3.new(nv.X, vel.Y, nv.Z)
        else
            if needed.Magnitude > MAX_PULL_SPEED then
                needed = needed.Unit * MAX_PULL_SPEED
            end
            local blended = cur:Lerp(needed, p)
            hrp.AssemblyLinearVelocity = Vector3.new(blended.X, vel.Y, blended.Z)
        end
    end

    local function latch(head, hrp)
        holdHead = head
        airSince = 0
        local off = flat(hrp.Position - head.Position)
        holdOffset = off.Magnitude > MAX_HEAD_OFFSET and off.Unit * MAX_HEAD_OFFSET or off
    end

    -- standing on the head: ride it
    local function updateStick(hum, hrp, dt, now, grounded)
        local head = holdHead
        if not head or not head.Parent then releaseStick() return end

        local hh = head.Parent:FindFirstChildOfClass("Humanoid")
        if not hh or hh.Health <= 0 then releaseStick() return end

        -- you moved: get off
        if hum.MoveDirection.Magnitude > 0.2 then releaseStick() return end

        -- slid or fell off (checked against the head itself, not FloorMaterial)
        if headUnderFeet(hum, hrp) == head then
            airSince = 0
        elseif airSince == 0 then
            airSince = now
        elseif now - airSince > 0.3 then
            releaseStick()
            return
        end

        local feetY = hrp.Position.Y - legLength(hum, hrp)
        local gap = feetY - (head.Position.Y + head.Size.Y / 2)
        if gap > 8 or gap < -4 then releaseStick() return end

        local follow = headVel(head)
        if follow.Magnitude > 260 then releaseStick() return end

        local s = math.clamp(stickyStickiness / 100, 0, 1)
        local pos = hrp.Position

        if STICKY_LEGIT then
            -- ride the head with velocity only: match its motion, ease toward its centre
            local err = flat(head.Position) - flat(pos)
            if err.Magnitude > 3 then releaseStick() return end
            if err.Magnitude < 0.15 then err = Vector3.zero end -- deadzone, no jitter

            local want = follow + err * (2 + 14 * s * s)
            local mine = flat(hrp.AssemblyLinearVelocity)
            local delta = want - mine
            local maxDv = (80 + 200 * s) * dt
            if delta.Magnitude > maxDv then delta = delta.Unit * maxDv end
            local nv = mine + delta
            hrp.AssemblyLinearVelocity = Vector3.new(nv.X, hrp.AssemblyLinearVelocity.Y, nv.Z)
        else
            -- hard lock
            local alpha = 1 - (1 - s * s) ^ (dt * 60)

            holdOffset = holdOffset * (1 - math.clamp(dt * 2 * s, 0, 1))
            if holdOffset.Magnitude > MAX_HEAD_OFFSET then
                holdOffset = holdOffset.Unit * MAX_HEAD_OFFSET
            end

            local goal = head.Position + holdOffset
            local newPos = Vector3.new(
                pos.X + (goal.X - pos.X) * alpha,
                pos.Y,
                pos.Z + (goal.Z - pos.Z) * alpha
            )
            hrp.CFrame = CFrame.new(newPos) * (hrp.CFrame - hrp.CFrame.Position)

            local mine = hrp.AssemblyLinearVelocity
            local matched = flat(mine):Lerp(follow, alpha)
            hrp.AssemblyLinearVelocity = Vector3.new(matched.X, mine.Y, matched.Z)
        end
    end

    track(UserInputService.JumpRequest:Connect(function()
        local now = os.clock()
        lastJumpReq = now
        if holdHead then
            -- jumping off: don't get pulled straight back onto the same head
            ignoreHead, ignoreUntil = holdHead, now + 1.0
            holdHead = nil
            airSince = 0
        end
    end))

    track(RunService.Heartbeat:Connect(guarded("sticky", function(dt)
        if not STICKY_ENABLED then
            if holdHead or armed then clearState() end
            return
        end

        local hum, hrp = getHumanoid(), getHRP()
        if not hum or not hrp or hum.Health <= 0 then
            clearState()
            return
        end

        dt = math.min(dt, 0.1) -- a lag spike must never cause a big jump
        local now = os.clock()
        local grounded = hum.FloorMaterial ~= Enum.Material.Air

        if holdHead then
            updateStick(hum, hrp, dt, now, grounded)
            return
        end

        -- landing on a head works even while Roblox still reports "falling"
        if armed and now - armedAt > 0.12 and hrp.AssemblyLinearVelocity.Y <= 1 then
            local under = headUnderFeet(hum, hrp)
            if under then
                armed = false
                pullTarget = nil
                landedAt = 0
                latch(under, hrp)
                return
            end
        end

        if not grounded then
            landedAt = 0
            if not armed and now - lastJumpReq <= 0.6 and now - lastRelease > RELEASE_COOLDOWN then
                armed, armedAt = true, now
                pullTarget = nil
                -- legit: a short human reaction delay before steering starts
                pullAt = now + (STICKY_LEGIT and (0.03 + math.random() * 0.05) or 0)
            end
            if armed then
                if now - armedAt > ARM_WINDOW then
                    armed = false
                    pullTarget = nil
                elseif now >= pullAt then
                    updatePull(hum, hrp, dt, now)
                end
            end
        elseif armed then
            -- landed: latch onto a head under your feet (short grace for floor flicker)
            if landedAt == 0 then landedAt = now end
            local head = headUnderFeet(hum, hrp)
            if head then
                armed = false
                pullTarget = nil
                landedAt = 0
                latch(head, hrp)
            elseif now - landedAt > LATCH_GRACE then
                armed = false
                pullTarget = nil
                landedAt = 0
            end
        end
    end)))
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
local pageRows = {}
local P = {}
local tabs = {}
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

    pageRows[page] = {}
    tabs[name] = {btn = btn, bar = bar, label = label, page = page, sub = sub}

    btn.MouseButton1Click:Connect(function() selectTab(name) end)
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

function UI.toggle(page, name, desc, state, onChange, id)
    local hasDesc = desc ~= nil and desc ~= ""
    local row = newRow(page, hasDesc and 54 or 42, name .. " " .. (desc or ""))
    makeLabels(row, name, desc, 80)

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
    switch.MouseButton1Click:Connect(function() obj.set(not state) end)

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
    makeLabels(row, name, desc, 100)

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
    run.MouseButton1Click:Connect(onRun)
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
end

local function closeGui()
    closeToken = closeToken + 1
    local my = closeToken
    menuOpen = false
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

closeBtn.MouseButton1Click:Connect(closeGui)
minBtn.MouseButton1Click:Connect(function()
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
    openBtn.MouseButton1Click:Connect(function()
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
local statusLabel = UI.info(P.ball, "Ball: searching", 36)

UI.section(P.ball, "Ball TP")
UI.toggle(P.ball, "Ball TP", "Pulls the ball into your hand, even out of other hands", BALLTP_ENABLED,
    function(s) BALLTP_ENABLED = s end, "ballTp")
UI.slider(P.ball, "Reach (studs)", 3, 40, ballTpReach, 0, function(v) ballTpReach = v end, "ballTpReach")
UI.slider(P.ball, "Strength (1 - 100)", 1, 100, ballTpStrength, 0, function(v) ballTpStrength = v end, "ballTpStrength")
UI.toggle(P.ball, "Air Balls Only", "Loose balls only count while they are in the air", BALLTP_AIR,
    function(s) BALLTP_AIR = s end, "ballTpAir")
UI.section(P.ball, "Pull Ball In")
UI.toggle(P.ball, "Pull Ball In", "Nudges the ball toward you (needs client physics)", BALLPULL_ENABLED,
    function(s)
        BALLPULL_ENABLED = s
        if s then boostSimRadius() end
    end, "ballPull")
UI.slider(P.ball, "Pull Range (studs)", 3, 40, ballPullRange, 0, function(v) ballPullRange = v end, "ballPullRange")
UI.slider(P.ball, "Pull Strength (1 - 100)", 1, 100, ballPullStrength, 0, function(v) ballPullStrength = v end, "ballPullStrength")

-- REACH
UI.section(P.reach, "Arm Extender")
UI.toggle(P.reach, "Arm Extender", "Hold click / R2 to stretch your arm to the ball", ARM_ENABLED,
    function(s)
        ARM_ENABLED = s
        if not s then FX.resetArm() end
    end, "arm")
UI.slider(P.reach, "Max Reach (studs)", 2, 60, armReach, 0, function(v) armReach = v end, "armReach")
UI.toggle(P.reach, "Arm Visual", "Off = your arm stays normal, the reach still works", ARM_VISUAL,
    function(s) ARM_VISUAL = s end, "armVisual")
UI.slider(P.reach, "Stretch (visual only)", 0.05, 8, armExtension, 2, function(v) armExtension = v end, "armExtension")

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
UI.slider(P.move, "Speed", 1, 200, loopSpeed, 0, function(v) loopSpeed = v end, "speedValue")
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

-- AUTO STICKY
UI.section(P.sticky, "Auto Sticky")
UI.toggle(P.sticky, "Auto Sticky", "Jump near a player to steer onto their head", STICKY_ENABLED,
    function(s) STICKY_ENABLED = s end, "sticky")
UI.slider(P.sticky, "Pull (0 - 100)", 0, 100, stickyPull, 0, function(v) stickyPull = v end, "stickyPull")
UI.slider(P.sticky, "Stickiness (0 - 100)", 0, 100, stickyStickiness, 0, function(v) stickyStickiness = v end, "stickyStick")
UI.slider(P.sticky, "Search Radius (studs)", 3, 30, stickyRadius, 0, function(v) stickyRadius = v end, "stickyRadius")
UI.section(P.sticky, "Legit")
UI.toggle(P.sticky, "Legit Mode", "Speed and acceleration capped, no teleporting", STICKY_LEGIT,
    function(s) STICKY_LEGIT = s end, "stickyLegit")
UI.slider(P.sticky, "Aim Cone (degrees)", 40, 360, stickyCone, 0, function(v) stickyCone = v end, "stickyCone")
UI.info(P.sticky, "Move or jump to get off a head. Jumping off will not pull you straight back onto the same player.", 44)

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
UI.toggle(P.settings, "Show FPS And Ping", "Adds FPS and ping to the HUD", SHOW_FPS,
    function(s) SHOW_FPS = s end, "showFps")
UI.section(P.settings, "Utility")
UI.toggle(P.settings, "Anti AFK", "Stops the idle kick", ANTIAFK_ENABLED,
    function(s) ANTIAFK_ENABLED = s end, "antiAfk")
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
end, "Rejoin")
UI.info(P.settings, "Menu: Right Shift or D-Pad Left. The K button on the left also opens it and can be dragged anywhere.", 40)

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
    BALLPULL_ENABLED = false
    clickDown = false
    for _, c in ipairs(conns) do
        pcall(function() c:Disconnect() end)
    end
    conns = {}
    pcall(FX.resetArm)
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
            btn.MouseButton1Click:Connect(function()
                cfgName = n
                cfgBox.Text = n
                loadConfig(n)
            end)
        end
    end

    refreshList()
    selectTab("Ball")

    -- auto-load config on start (runs once everything above exists)
    function CFG.start()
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

            local ball = getFootball()
            local hrp = getHRP()
            if ball then
                local dist = hrp and math.floor((ball.Position - hrp.Position).Magnitude) or 0
                statusLabel.Text = "Ball: " .. ball.Name .. "  -  " .. dist .. " studs"
                statusLabel.TextColor3 = C.good
            else
                statusLabel.Text = "No loose football found"
                statusLabel.TextColor3 = C.bad
            end

            if HUD_ENABLED then
                local dot = "+ "
                local lines = {}
                local function add(t) table.insert(lines, dot .. t) end
                if STICKY_ENABLED then add("Auto Sticky" .. (FX.stickyLocked() and "  (locked)" or "")) end
                if BALLTP_ENABLED then add("Ball TP") end
                if BALLPULL_ENABLED then add("Pull Ball In") end
                if ARM_ENABLED then add("Arm Extender") end
                if BOOST_ENABLED then add("Boost " .. boostStrength) end
                if DIVE_ENABLED then add("Dive Boost " .. diveStrength) end
                if PULL_ENABLED and (PULL_ALWAYS or PULL_CLICK) then
                    add("Vector Pull" .. (PULL_ALWAYS and "  (always)" or ""))
                end
                if SPEED_ENABLED then add("Speed " .. loopSpeed) end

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
track(UserInputService.InputBegan:Connect(function(input, gp)
    -- menu key: Right Shift (keyboard) / D-Pad Left (controller)
    if input.KeyCode == Enum.KeyCode.RightShift or input.KeyCode == Enum.KeyCode.DPadLeft then
        if not UserInputService:GetFocusedTextBox() then
            toggleGui()
            return
        end
    end
    if gp then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.KeyCode == Enum.KeyCode.ButtonR2 then
        clickDown = true
    end
end))

track(UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.KeyCode == Enum.KeyCode.ButtonR2 then
        clickDown = false
    end
end))

CFG.start()
