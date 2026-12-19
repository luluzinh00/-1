-- Menu Delta Mobile — otimizado e silencioso (sem logs no console)

-- ================= CRIA UI PRIMEIRO =================
local Players          = game:GetService("Players")
local TweenService     = game:GetService("TweenService")
local RunService       = game:GetService("RunService")
local StarterGui       = game:GetService("StarterGui")
local UserInputService = game:GetService("UserInputService")
local Lighting         = game:GetService("Lighting")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ReplicatedFirst   = game:GetService("ReplicatedFirst")
local CollectionService = game:GetService("CollectionService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local camera = workspace.CurrentCamera

local old = playerGui:FindFirstChild("DraggableMenu")
if old then old:Destroy() end

local HIGH_ZINDEX      = 400
local HIGH_ZINDEX_BALL = 500
local HIGH_DISPLAY_ORDER = 9999

local gui = Instance.new("ScreenGui")
gui.Name = "DraggableMenu"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = HIGH_DISPLAY_ORDER
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = playerGui

local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 60, 0, 60)
button.Position = UDim2.new(1, -80, 1, -80)
button.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
button.Text = ""
button.AutoButtonColor = false
button.ZIndex = HIGH_ZINDEX_BALL
button.Parent = gui

local cornerButton = Instance.new("UICorner")
cornerButton.CornerRadius = UDim.new(1, 0)
cornerButton.Parent = button

local menu = Instance.new("Frame")
menu.Size = UDim2.new(0, 300, 0, 400)
menu.Position = UDim2.new(0.5, 0, 0.5, 0)
menu.AnchorPoint = Vector2.new(0.5, 0.5)
menu.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
menu.Visible = false
menu.ZIndex = HIGH_ZINDEX
menu.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
title.Text = "Meu Menu"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 18
title.ZIndex = HIGH_ZINDEX
title.Parent = menu

local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, 0, 1, -35)
scrollFrame.Position = UDim2.new(0, 0, 0, 35)
scrollFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
scrollFrame.ScrollBarThickness = 6
scrollFrame.ScrollingEnabled = true
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(100, 100, 100)
scrollFrame.ZIndex = HIGH_ZINDEX
scrollFrame.Parent = menu

local uiList = Instance.new("UIListLayout")
uiList.Padding = UDim.new(0, 8)
uiList.HorizontalAlignment = Enum.HorizontalAlignment.Center
uiList.SortOrder = Enum.SortOrder.LayoutOrder
uiList.Parent = scrollFrame

local padding = Instance.new("UIPadding")
padding.PaddingTop = UDim.new(0, 10)
padding.PaddingBottom = UDim.new(0, 10)
padding.Parent = scrollFrame

-- ================= BOTÃO VERDE: drag + clique =================
do
	local dragInput, dragStart, startPos
	local isDragging = false
	local DRAG_THRESHOLD = 5

	button.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.Touch then
			if dragInput then return end
			dragInput = input
			dragStart = input.Position
			startPos = button.Position
			isDragging = false
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if input == dragInput then
			local delta = input.Position - dragStart
			if not isDragging and delta.Magnitude > DRAG_THRESHOLD then
				isDragging = true
			end
			if isDragging then
				button.Position = UDim2.new(
					startPos.X.Scale, startPos.X.Offset + delta.X,
					startPos.Y.Scale, startPos.Y.Offset + delta.Y
				)
			end
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input == dragInput then
			if not isDragging then
				menu.Visible = not menu.Visible
				if menu.Visible then menu.ZIndex = HIGH_ZINDEX end
			end
			dragInput, dragStart, startPos = nil, nil, nil
			isDragging = false
		end
	end)
end

-- ================= HELPERS =================
local GREEN_ON   = Color3.fromRGB(50, 200, 50)
local PURPLE_OFF = Color3.fromRGB(160, 32, 240)
local RED_OFF    = Color3.fromRGB(200, 50, 50)
local GREY_OFF   = Color3.fromRGB(50, 50, 50)

local function createButton(text, color)
	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(1, -20, 0, 36)
	btn.BackgroundColor3 = color
	btn.Text = text
	btn.TextColor3 = Color3.fromRGB(255, 255, 255)
	btn.Font = Enum.Font.SourceSans
	btn.TextSize = 12
	btn.TextWrapped = true
	btn.ZIndex = HIGH_ZINDEX
	btn.Parent = scrollFrame
	return btn
end

local function createHorizontalFrame()
	local frame = Instance.new("Frame")
	frame.Size = UDim2.new(1, -20, 0, 36)
	frame.BackgroundTransparency = 1
	frame.ZIndex = HIGH_ZINDEX
	frame.Parent = scrollFrame
	local layout = Instance.new("UIListLayout")
	layout.FillDirection = Enum.FillDirection.Horizontal
	layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
	layout.VerticalAlignment = Enum.VerticalAlignment.Center
	layout.Padding = UDim.new(0, 8)
	layout.Parent = frame
	return frame, layout
end

local function createLabel(text, color)
	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, -20, 0, 36)
	label.BackgroundColor3 = color
	label.Text = text
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.Font = Enum.Font.SourceSansBold
	label.TextSize = 14
	label.ZIndex = HIGH_ZINDEX
	label.Parent = scrollFrame
	return label
end

local function safeRun(fn)
	task.spawn(function()
		pcall(fn)
	end)
end

local function onClick(btn, fn)
	btn.MouseButton1Click:Connect(function()
		pcall(fn)
	end)
end

-- ============================================================
-- 🚀 CACHE GLOBAL de ProximityPrompts
-- ============================================================
local allPrompts = {}
local function trackPrompt(p)
	if p:IsA("ProximityPrompt") then allPrompts[p] = true end
end
for _, v in ipairs(workspace:GetDescendants()) do trackPrompt(v) end
workspace.DescendantAdded:Connect(trackPrompt)
workspace.DescendantRemoving:Connect(function(p)
	if p:IsA("ProximityPrompt") then allPrompts[p] = nil end
end)

-- ============================================================
-- ROW compartilhado: [+FPS] [TP Block]
-- ============================================================
local fpsTpRow = createHorizontalFrame()

-- ===================== +FPS (culling + downgrade de texturas) =====================
safeRun(function()
	local enabled = false
	local conns = {}
	local scanThread = nil
	local cullThread = nil

	local CULL_INTERVAL     = 0.08
	local MAX_RENDER_DIST   = 280
	local TEXTURE_DIST      = 80
	local LARGE_PART_THRESH = 50
	local SCREEN_MARGIN     = 500

	local storedSky     = {}
	local storedAtmos   = {}
	local storedPostFX  = {}
	local storedEffects = {}

	local partCache       = {}
	local culledParts     = {}
	local downgradedMat   = {}
	local downgradedDec   = {}
	local downgradedTex   = {}

	local function stripLightingItem(c)
		if c:IsA("Sky") then
			table.insert(storedSky, c)
			c.Parent = nil
		elseif c:IsA("Atmosphere") then
			table.insert(storedAtmos, c)
			c.Parent = nil
		elseif c:IsA("PostEffect") then
			if c.Enabled then
				table.insert(storedPostFX, c)
				c.Enabled = false
			end
		end
	end

	local function isEffect(o)
		return o:IsA("ParticleEmitter")
			or o:IsA("Fire")
			or o:IsA("Smoke")
			or o:IsA("Sparkles")
			or o:IsA("Beam")
			or o:IsA("Trail")
	end

	local function disableEffect(e)
		storedEffects[e] = true
		e.Enabled = false
	end

	local function isCharPart(part)
		if not part or not part:IsA("BasePart") then return false end
		local cur = part.Parent
		while cur and cur ~= workspace do
			if cur:IsA("Model") then
				if Players:GetPlayerFromCharacter(cur) then return true end
				if cur:FindFirstChildOfClass("Humanoid") then return true end
			end
			cur = cur.Parent
		end
		return false
	end

	local function isLargePart(part)
		if not part or not part:IsA("BasePart") then return false end
		local s = part.Size
		return s.X > LARGE_PART_THRESH or s.Y > LARGE_PART_THRESH or s.Z > LARGE_PART_THRESH
	end

	local function isCullable(part)
		return part:IsA("BasePart") and not isCharPart(part) and not isLargePart(part)
	end

	local function scanEffects()
		local count = 0
		for _, o in ipairs(workspace:GetDescendants()) do
			if not enabled then return end
			if isEffect(o) and o.Enabled then
				disableEffect(o)
			end
			count = count + 1
			if count % 1000 == 0 then task.wait() end
		end
	end

	local function restoreLighting()
		for _, s in ipairs(storedSky) do
			if s and s.Parent == nil then s.Parent = Lighting end
		end
		storedSky = {}
		for _, a in ipairs(storedAtmos) do
			if a and a.Parent == nil then a.Parent = Lighting end
		end
		storedAtmos = {}
		for _, e in ipairs(storedPostFX) do
			if e and e.Parent then e.Enabled = true end
		end
		storedPostFX = {}
	end

	local function restoreEffects()
		for e in pairs(storedEffects) do
			if e and e.Parent then e.Enabled = true end
		end
		storedEffects = {}
	end

	local function downgradeTextures(part)
		if not downgradedMat[part] and part.Material ~= Enum.Material.SmoothPlastic then
			downgradedMat[part] = part.Material
			part.Material = Enum.Material.SmoothPlastic
		end
		for _, child in ipairs(part:GetChildren()) do
			if child:IsA("Decal") then
				if downgradedDec[child] == nil and child.Transparency < 1 then
					downgradedDec[child] = child.Transparency
					child.Transparency = 1
				end
			elseif child:IsA("Texture") then
				if downgradedTex[child] == nil and child.Transparency < 1 then
					downgradedTex[child] = child.Transparency
					child.Transparency = 1
				end
			end
		end
	end

	local function restoreTextures(part)
		local mat = downgradedMat[part]
		if mat then
			part.Material = mat
			downgradedMat[part] = nil
		end
		for _, child in ipairs(part:GetChildren()) do
			if child:IsA("Decal") and downgradedDec[child] ~= nil then
				child.Transparency = downgradedDec[child]
				downgradedDec[child] = nil
			elseif child:IsA("Texture") and downgradedTex[child] ~= nil then
				child.Transparency = downgradedTex[child]
				downgradedTex[child] = nil
			end
		end
	end

	local function isCompletelyOffScreen(part, camPos, vp, margin, fovFactor)
		local pos = part.Position
		local dx = pos.X - camPos.X
		local dy = pos.Y - camPos.Y
		local dz = pos.Z - camPos.Z
		local dist = math.sqrt(dx*dx + dy*dy + dz*dz)

		if dist > MAX_RENDER_DIST then
			return true, dist
		end
		if dist < 10 then
			return false, dist
		end

		local sp, onScreen = camera:WorldToViewportPoint(pos)
		if onScreen then
			return false, dist
		end

		if sp.Z <= 0 then
			return true, dist
		end

		local size = part.Size
		local maxDim = math.max(size.X, math.max(size.Y, size.Z))
		local screenRadius = (maxDim * 0.5 * fovFactor) / sp.Z

		if sp.X + screenRadius < -margin then return true, dist end
		if sp.X - screenRadius > vp.X + margin then return true, dist end
		if sp.Y + screenRadius < -margin then return true, dist end
		if sp.Y - screenRadius > vp.Y + margin then return true, dist end

		return false, dist
	end

	local function computeFovFactor()
		local vp = camera.ViewportSize
		local fov = camera.FieldOfView
		if fov <= 0 or fov >= 180 then fov = 70 end
		local tanHalfFov = math.tan(math.rad(fov) * 0.5)
		return vp.Y / (2 * tanHalfFov)
	end

	local function applyCullNow(part)
		if not enabled then return end
		if not part or not part.Parent or not isCullable(part) then return end

		local camPos = camera.CFrame.Position
		local vp = camera.ViewportSize
		local fovFactor = computeFovFactor()

		local shouldCull = isCompletelyOffScreen(part, camPos, vp, SCREEN_MARGIN, fovFactor)

		if shouldCull then
			if not culledParts[part] then
				part.LocalTransparencyModifier = 1
				culledParts[part] = true
			end
		else
			if culledParts[part] then
				part.LocalTransparencyModifier = 0
				culledParts[part] = nil
			end
		end
	end

	local function refreshPartCache()
		partCache = {}
		local count = 0
		local camPos = camera.CFrame.Position
		local maxDistSq = MAX_RENDER_DIST * MAX_RENDER_DIST
		for _, obj in ipairs(workspace:GetDescendants()) do
			if not enabled then return end
			if isCullable(obj) then
				partCache[obj] = true
				local pos = obj.Position
				local dx = pos.X - camPos.X
				local dy = pos.Y - camPos.Y
				local dz = pos.Z - camPos.Z
				if dx*dx + dy*dy + dz*dz > maxDistSq then
					if not culledParts[obj] then
						obj.LocalTransparencyModifier = 1
						culledParts[obj] = true
					end
				end
			end
			count = count + 1
			if count % 1000 == 0 then task.wait() end
		end
	end

	local function cullTick()
		if not enabled then return end
		local camPos = camera.CFrame.Position
		local vp = camera.ViewportSize
		local fovFactor = computeFovFactor()

		local count = 0
		for part in pairs(partCache) do
			if not enabled then return end

			if not part.Parent or not isCullable(part) then
				partCache[part] = nil
				if culledParts[part] then culledParts[part] = nil end
			else
				local shouldCull, dist = isCompletelyOffScreen(part, camPos, vp, SCREEN_MARGIN, fovFactor)

				if shouldCull then
					if not culledParts[part] then
						part.LocalTransparencyModifier = 1
						culledParts[part] = true
					end
				else
					if culledParts[part] then
						part.LocalTransparencyModifier = 0
						culledParts[part] = nil
					end
					if dist and dist > TEXTURE_DIST then
						downgradeTextures(part)
					else
						restoreTextures(part)
					end
				end

				count = count + 1
				if count % 200 == 0 then task.wait() end
			end
		end
	end

	local function restoreAllCulling()
		for part in pairs(culledParts) do
			if part and part.Parent then
				part.LocalTransparencyModifier = 0
			end
		end
		culledParts = {}

		for part, mat in pairs(downgradedMat) do
			if part and part.Parent then part.Material = mat end
		end
		downgradedMat = {}

		for decal, trans in pairs(downgradedDec) do
			if decal and decal.Parent then decal.Transparency = trans end
		end
		downgradedDec = {}

		for tex, trans in pairs(downgradedTex) do
			if tex and tex.Parent then tex.Transparency = trans end
		end
		downgradedTex = {}
	end

	local function start()
		if enabled then return end
		enabled = true

		for _, c in ipairs(Lighting:GetChildren()) do stripLightingItem(c) end
		scanEffects()

		table.insert(conns, workspace.DescendantAdded:Connect(function(d)
			if not enabled then return end
			if isEffect(d) and d.Parent and d.Enabled then
				disableEffect(d)
			end
			if isCullable(d) then
				partCache[d] = true
				applyCullNow(d)
				task.defer(function()
					if enabled and d and d.Parent then
						applyCullNow(d)
					end
				end)
			end
		end))

		table.insert(conns, workspace.DescendantRemoving:Connect(function(d)
			if partCache[d] then partCache[d] = nil end
		end))

		scanThread = task.spawn(function()
			while enabled do
				task.wait(1.5)
				if not enabled then break end
				scanEffects()
			end
		end)

		table.insert(conns, Lighting.ChildAdded:Connect(function(ch)
			if enabled then stripLightingItem(ch) end
		end))

		task.spawn(function()
			refreshPartCache()
			if not enabled then return end
			cullTick()
			if not enabled then return end
			cullThread = task.spawn(function()
				while enabled do
					if not enabled then break end
					cullTick()
					task.wait(CULL_INTERVAL)
				end
			end)
		end)
	end

	local function stop()
		if not enabled then return end
		enabled = false
		if scanThread then task.cancel(scanThread) scanThread = nil end
		if cullThread then task.cancel(cullThread) cullThread = nil end
		for _, c in ipairs(conns) do c:Disconnect() end
		conns = {}
		restoreLighting()
		restoreEffects()
		restoreAllCulling()
		partCache = {}
	end

	-- +FPS button (50% da row)
	local texBtn = Instance.new("TextButton")
	texBtn.Size = UDim2.new(0.5, -4, 1, 0)
	texBtn.BackgroundColor3 = RED_OFF
	texBtn.Text = "+FPS: OFF"
	texBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	texBtn.Font = Enum.Font.SourceSans
	texBtn.TextSize = 12
	texBtn.TextWrapped = true
	texBtn.ZIndex = HIGH_ZINDEX
	texBtn.LayoutOrder = 1
	texBtn.Parent = fpsTpRow

	onClick(texBtn, function()
		if not enabled then
			start()
			texBtn.Text = "+FPS: ON"
			texBtn.BackgroundColor3 = GREEN_ON
		else
			stop()
			texBtn.Text = "+FPS: OFF"
			texBtn.BackgroundColor3 = RED_OFF
		end
	end)
end)

-- ===================== TP BLOCK (bloqueia TODOS os teleportes) =====================
safeRun(function()
	local teleportBlockEnabled = false
	local tpLastPos = nil
	local tpLastCFrame = nil
	local tpCooldown = 0

	-- ✅ Bloqueia QUALQUER mudança brusca de posição (forward/backward/lateral)
	RunService.Heartbeat:Connect(function(dt)
		if not teleportBlockEnabled then
			tpLastPos = nil
			tpLastCFrame = nil
			tpCooldown = 0
			return
		end

		local char = player.Character
		local root = char and char:FindFirstChild("HumanoidRootPart")
		if not root then
			tpLastPos = nil
			tpLastCFrame = nil
			return
		end

		tpCooldown = math.max(0, tpCooldown - dt)

		if tpLastPos and tpLastCFrame and tpCooldown <= 0 then
			local moved = (root.Position - tpLastPos).Magnitude
			local h = char:FindFirstChildOfClass("Humanoid")
			local ws = h and h.WalkSpeed or 16

			-- ✅ Threshold generoso baseado na WalkSpeed atual
			-- Buffer de segurança: 1.5x a velocidade normal + 5 studs
			local maxAllowed = math.max(ws, 16) * dt * 1.5 + 5

			if moved > maxAllowed then
				-- 🚫 TELEPORTE DETECTADO → restaura posição anterior
				root.CFrame = tpLastCFrame
				tpCooldown = 0.1
				return
			end
		end

		tpLastPos = root.Position
		tpLastCFrame = root.CFrame
	end)

	-- TP Block button (50% da row, ao lado do +FPS)
	local tpBtn = Instance.new("TextButton")
	tpBtn.Size = UDim2.new(0.5, -4, 1, 0)
	tpBtn.BackgroundColor3 = RED_OFF
	tpBtn.Text = "TP Block: OFF"
	tpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	tpBtn.Font = Enum.Font.SourceSans
	tpBtn.TextSize = 12
	tpBtn.TextWrapped = true
	tpBtn.ZIndex = HIGH_ZINDEX
	tpBtn.LayoutOrder = 2
	tpBtn.Parent = fpsTpRow

	onClick(tpBtn, function()
		if not teleportBlockEnabled then
			teleportBlockEnabled = true
			tpBtn.Text = "TP Block: ON"
			tpBtn.BackgroundColor3 = GREEN_ON
			tpLastPos = nil
			tpLastCFrame = nil
			tpCooldown = 0
		else
			teleportBlockEnabled = false
			tpBtn.Text = "TP Block: OFF"
			tpBtn.BackgroundColor3 = RED_OFF
			tpLastPos = nil
			tpLastCFrame = nil
			tpCooldown = 0
		end
	end)
end)

-- ===================== ESP =====================
safeRun(function()
	local espEnabled = false
	local lightColors = {
		["Azul"]     = Color3.fromRGB(173, 216, 230),
		["Vermelho"] = Color3.fromRGB(255, 150, 150),
		["Verde"]    = Color3.fromRGB(144, 238, 144),
		["Amarelo"]  = Color3.fromRGB(255, 255, 200)
	}
	local colorNames = {"Azul", "Vermelho", "Verde", "Amarelo"}
	local currentColorIndex = 1
	local currentColor = lightColors[colorNames[currentColorIndex]]
	local highlights = {}

	local function addHighlight(c)
		if not c or highlights[c] then return end
		if not c:FindFirstChildOfClass("Humanoid") then return end
		local h = Instance.new("Highlight")
		h.FillColor = currentColor
		h.OutlineColor = currentColor
		h.FillTransparency = 0.5
		h.OutlineTransparency = 0
		h.Parent = c
		highlights[c] = h
	end

	local function removeHighlight(c)
		if highlights[c] then highlights[c]:Destroy() highlights[c] = nil end
	end

	local function applyESP()
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= player and p.Character then addHighlight(p.Character) end
		end
	end

	local function removeESP()
		for c in pairs(highlights) do removeHighlight(c) end
	end

	Players.PlayerAdded:Connect(function(p)
		p.CharacterAdded:Connect(function(c) if espEnabled then addHighlight(c) end end)
	end)
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= player then
			p.CharacterAdded:Connect(function(c) if espEnabled then addHighlight(c) end end)
		end
	end
	Players.PlayerRemoving:Connect(function(p)
		if p.Character then removeHighlight(p.Character) end
	end)

	local espFrame = createHorizontalFrame()

	local espToggle = Instance.new("TextButton")
	espToggle.Size = UDim2.new(0.5, -4, 1, 0)
	espToggle.BackgroundColor3 = RED_OFF
	espToggle.Text = "ESP: OFF"
	espToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
	espToggle.Font = Enum.Font.SourceSans
	espToggle.TextSize = 14
	espToggle.ZIndex = HIGH_ZINDEX
	espToggle.Parent = espFrame

	onClick(espToggle, function()
		espEnabled = not espEnabled
		if espEnabled then
			espToggle.Text = "ESP: ON"
			espToggle.BackgroundColor3 = GREEN_ON
			applyESP()
		else
			espToggle.Text = "ESP: OFF"
			espToggle.BackgroundColor3 = RED_OFF
			removeESP()
		end
	end)

	local colorBtn = Instance.new("TextButton")
	colorBtn.Size = UDim2.new(0.5, -4, 1, 0)
	colorBtn.BackgroundColor3 = currentColor
	colorBtn.Text = "Cor: " .. colorNames[currentColorIndex]
	colorBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
	colorBtn.Font = Enum.Font.SourceSans
	colorBtn.TextSize = 13
	colorBtn.ZIndex = HIGH_ZINDEX
	colorBtn.Parent = espFrame

	onClick(colorBtn, function()
		currentColorIndex = currentColorIndex % #colorNames + 1
		currentColor = lightColors[colorNames[currentColorIndex]]
		colorBtn.Text = "Cor: " .. colorNames[currentColorIndex]
		colorBtn.BackgroundColor3 = currentColor
		for _, h in pairs(highlights) do
			h.FillColor = currentColor
			h.OutlineColor = currentColor
		end
	end)
end)

-- ===================== VELOCIDADE (adaptativa + anti-rubberband) =====================
safeRun(function()
	local speedEnabled = false
	local currentSpeed = 16
	local appliedSpeed = 16
	local DEFAULT_SPEED = 16
	local MAX_SPEED = 80
	local RAMP_STEP = 2
	local JITTER_RANGE = 3
	local idleTimer = 0
	local IDLE_THRESHOLD = 0.5

	local lastPos = nil
	local lastCFrame = nil
	local lastHorizVel = nil
	local rbCooldown = 0
	local lastSetSpeed = nil  -- ✅ rastreia o que aplicamos (para detectar mudança do jogo)

	local function resetAntiRB()
		lastPos = nil
		lastCFrame = nil
		lastHorizVel = nil
		rbCooldown = 0
	end

	local function getHumanoid()
		local c = player.Character
		return c and c:FindFirstChildOfClass("Humanoid")
	end

	local headerFrame = createHorizontalFrame()

	local speedLabel = Instance.new("TextLabel")
	speedLabel.Size = UDim2.new(0.5, -4, 1, 0)
	speedLabel.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
	speedLabel.Text = "Velocidade: 16"
	speedLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
	speedLabel.Font = Enum.Font.SourceSansBold
	speedLabel.TextSize = 13
	speedLabel.ZIndex = HIGH_ZINDEX
	speedLabel.Parent = headerFrame

	local speedToggle = Instance.new("TextButton")
	speedToggle.Size = UDim2.new(0.5, -4, 1, 0)
	speedToggle.BackgroundColor3 = RED_OFF
	speedToggle.Text = "Velocidade: OFF"
	speedToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
	speedToggle.Font = Enum.Font.SourceSansBold
	speedToggle.TextSize = 13
	speedToggle.ZIndex = HIGH_ZINDEX
	speedToggle.Parent = headerFrame

	local speedFrame = createHorizontalFrame()

	local minusBtn = Instance.new("TextButton")
	minusBtn.Size = UDim2.new(0.5, -4, 1, 0)
	minusBtn.BackgroundColor3 = RED_OFF
	minusBtn.Text = "-2"
	minusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	minusBtn.Font = Enum.Font.SourceSansBold
	minusBtn.TextSize = 18
	minusBtn.ZIndex = HIGH_ZINDEX
	minusBtn.Parent = speedFrame
	onClick(minusBtn, function()
		if not speedEnabled then return end
		-- ✅ Usa WalkSpeed atual como base (adaptativo)
		local h = getHumanoid()
		if not h then return end
		currentSpeed = math.max(0, h.WalkSpeed - 2)
		appliedSpeed = currentSpeed
		h.WalkSpeed = currentSpeed
		lastSetSpeed = currentSpeed
		speedLabel.Text = "Velocidade: " .. math.floor(currentSpeed)
	end)

	local plusBtn = Instance.new("TextButton")
	plusBtn.Size = UDim2.new(0.5, -4, 1, 0)
	plusBtn.BackgroundColor3 = GREEN_ON
	plusBtn.Text = "+2"
	plusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	plusBtn.Font = Enum.Font.SourceSansBold
	plusBtn.TextSize = 18
	plusBtn.ZIndex = HIGH_ZINDEX
	plusBtn.Parent = speedFrame
	onClick(plusBtn, function()
		if not speedEnabled then return end
		local h = getHumanoid()
		if not h then return end
		if h.WalkSpeed >= MAX_SPEED then return end
		currentSpeed = math.min(MAX_SPEED, h.WalkSpeed + 2)
		appliedSpeed = currentSpeed
		h.WalkSpeed = currentSpeed
		lastSetSpeed = currentSpeed
		speedLabel.Text = "Velocidade: " .. math.floor(currentSpeed)
	end)

	onClick(speedToggle, function()
		speedEnabled = not speedEnabled
		if speedEnabled then
			-- ✅ Ao LIGAR, adota WalkSpeed atual como base (não força 16)
			local h = getHumanoid()
			if h then
				currentSpeed = h.WalkSpeed
				appliedSpeed = h.WalkSpeed
				lastSetSpeed = h.WalkSpeed
			end
			speedToggle.Text = "Velocidade: ON"
			speedToggle.BackgroundColor3 = GREEN_ON
			speedLabel.Text = "Velocidade: " .. math.floor(currentSpeed)
			resetAntiRB()
		else
			speedToggle.Text = "Velocidade: OFF"
			speedToggle.BackgroundColor3 = RED_OFF
			currentSpeed = DEFAULT_SPEED
			appliedSpeed = DEFAULT_SPEED
			lastSetSpeed = nil
			idleTimer = 0
			resetAntiRB()
			local h = getHumanoid()
			if h then h.WalkSpeed = DEFAULT_SPEED end
		end
	end)

	player.CharacterAdded:Connect(function(c)
		local h = c:WaitForChild("Humanoid")
		appliedSpeed = DEFAULT_SPEED
		idleTimer = 0
		lastSetSpeed = nil
		resetAntiRB()
		if speedEnabled then
			currentSpeed = DEFAULT_SPEED
			h.WalkSpeed = DEFAULT_SPEED
		end
	end)

	RunService.Heartbeat:Connect(function(dt)
		if not speedLabel.Parent then return end
		local h = getHumanoid()
		if not h then return end
		local char = player.Character
		local root = char and char:FindFirstChild("HumanoidRootPart")

		if not speedEnabled then
			-- OFF: mostra a velocidade real
			local realSpeed = math.floor(h.WalkSpeed + 0.5)
			local newText = "Velocidade: " .. realSpeed
			if speedLabel.Text ~= newText then speedLabel.Text = newText end
			lastSetSpeed = nil
			resetAntiRB()
			return
		end

		-- ===== ADAPTAÇÃO A EFEITOS DO JOGO =====
		-- Se o jogo mudou WalkSpeed significativamente, aceita como novo alvo
		if lastSetSpeed and math.abs(h.WalkSpeed - lastSetSpeed) > 3 then
			-- Efeito do jogo (lentidão/velocidade) detectado → aceita
			currentSpeed = h.WalkSpeed
			appliedSpeed = h.WalkSpeed
			lastSetSpeed = h.WalkSpeed
			idleTimer = 0
			speedLabel.Text = "Velocidade: " .. math.floor(currentSpeed)
			return  -- pula o resto neste frame
		end

		-- ===== ANTI-RUBBERBAND (backward) =====
		if root then
			rbCooldown = math.max(0, rbCooldown - dt)
			local curPos = root.Position
			local curVel = root.AssemblyLinearVelocity

			if lastPos and rbCooldown <= 0 then
				local horizDisp = Vector3.new(curPos.X - lastPos.X, 0, curPos.Z - lastPos.Z)
				local horizMoved = horizDisp.Magnitude
				local maxHoriz = math.max(appliedSpeed, currentSpeed) * dt * 2 + 2

				if horizMoved > maxHoriz and lastHorizVel and lastHorizVel.Magnitude > 1 then
					local dispDir = horizDisp.Unit
					local dot = dispDir:Dot(lastHorizVel.Unit)
					if dot < -0.3 then
						root.CFrame = lastCFrame
						rbCooldown = 0.1
						return
					end
				end
			end

			local horizVel = Vector3.new(curVel.X, 0, curVel.Z)
			if horizVel.Magnitude > 1 then
				lastHorizVel = horizVel
			end
			lastPos = curPos
			lastCFrame = root.CFrame
		end

		-- ===== LÓGICA NORMAL (ramp + jitter + idle decay) =====
		local isMoving = h.MoveDirection.Magnitude > 0.1

		if isMoving then
			idleTimer = 0
			if appliedSpeed < currentSpeed then
				appliedSpeed = math.min(currentSpeed, appliedSpeed + RAMP_STEP)
			elseif appliedSpeed > currentSpeed then
				appliedSpeed = math.max(currentSpeed, appliedSpeed - RAMP_STEP)
			end
			local jitter = math.random(-JITTER_RANGE, JITTER_RANGE)
			local finalSpeed = math.min(MAX_SPEED, math.max(DEFAULT_SPEED, appliedSpeed + jitter))
			if math.abs(h.WalkSpeed - finalSpeed) > 0.5 then
				h.WalkSpeed = finalSpeed
				lastSetSpeed = finalSpeed
			end
		else
			idleTimer = idleTimer + dt
			if idleTimer > IDLE_THRESHOLD then
				if appliedSpeed > DEFAULT_SPEED then
					appliedSpeed = math.max(DEFAULT_SPEED, appliedSpeed - RAMP_STEP * 2)
				end
				if h.WalkSpeed > DEFAULT_SPEED then
					h.WalkSpeed = math.max(DEFAULT_SPEED, h.WalkSpeed - RAMP_STEP * 2)
					lastSetSpeed = h.WalkSpeed
				end
			end
		end

		local newText = "Velocidade: " .. math.floor(currentSpeed)
		if speedLabel.Text ~= newText then speedLabel.Text = newText end
	end)
end)

-- ================= ACELERAR + VISÃO =================
safeRun(function()
	local holdBypassEnabled = false
	local holdConns = {}
	local origHoldDurations = {}
	local origMaxDist       = {}
	local origFireServer    = {}
	local origTweenCreate   = nil

	local function hookPrompt(p)
		if not p:IsA("ProximityPrompt") then return end
		if origHoldDurations[p] == nil then
			origHoldDurations[p] = p.HoldDuration
			origMaxDist[p] = p.MaxActivationDistance
		end
		p.HoldDuration = 0
		p.MaxActivationDistance = origMaxDist[p] * 3
	end

	local function unhookPrompt(p)
		if not p:IsA("ProximityPrompt") then return end
		if origHoldDurations[p] ~= nil then
			p.HoldDuration = origHoldDurations[p]
			p.MaxActivationDistance = origMaxDist[p]
		end
	end

	local function restaurarTudo()
		for p in pairs(origHoldDurations) do
			if p and p.Parent then unhookPrompt(p) end
		end
		origHoldDurations = {}
		origMaxDist = {}
		if origTweenCreate then
			TweenService.Create = origTweenCreate
			origTweenCreate = nil
		end
		for _, obj in ipairs(origFireServer) do
			if obj.evt and obj.evt.Parent and obj.fn then
				obj.evt.FireServer = obj.fn
			end
		end
		origFireServer = {}
	end

	local function ativarBypass()
		if holdBypassEnabled then return end
		holdBypassEnabled = true
		for p in pairs(allPrompts) do hookPrompt(p) end
		table.insert(holdConns, workspace.DescendantAdded:Connect(function(v)
			if holdBypassEnabled and v:IsA("ProximityPrompt") then
				hookPrompt(v)
			end
		end))
		origTweenCreate = TweenService.Create
		TweenService.Create = function(self, obj, info, goal)
			if holdBypassEnabled and goal and (goal.Size or goal.Transparency) then
				local ok, cloned = pcall(function() return info:Clone() end)
				if ok and cloned then
					cloned.Time = 0.05
					return origTweenCreate(self, obj, cloned, goal)
				end
			end
			return origTweenCreate(self, obj, info, goal)
		end
		local KW = {"hold","progress","charge","bar","action","interact","fill","load","use"}
		local function concluir(args)
			local n = {}
			for i, v in ipairs(args) do
				if typeof(v) == "number" then n[i] = 1
				elseif typeof(v) == "boolean" and not v then n[i] = true
				else n[i] = v end
			end
			return n
		end
		local hooked = {}
		local function hook(r)
			if not r:IsA("RemoteEvent") then return end
			if hooked[r] then return end
			local nm = r.Name:lower()
			local rel = false
			for _, kw in ipairs(KW) do
				if nm:find(kw, 1, true) then rel = true break end
			end
			if not rel then return end
			hooked[r] = true
			local oldFire = r.FireServer
			table.insert(origFireServer, {evt = r, fn = oldFire})
			r.FireServer = function(self, ...)
				if holdBypassEnabled then
					return oldFire(self, unpack(concluir({...})))
				else
					return oldFire(self, ...)
				end
			end
		end
		for _, c in ipairs({ReplicatedStorage, ReplicatedFirst, workspace}) do
			for _, o in ipairs(c:GetDescendants()) do hook(o) end
		end
	end

	local function desativarBypass()
		if not holdBypassEnabled then return end
		holdBypassEnabled = false
		for _, c in ipairs(holdConns) do c:Disconnect() end
		holdConns = {}
		restaurarTudo()
	end

	local visionEnabled = false
	local orig = {}
	local origAtmospheres = {}
	local origScripts = {}
	local visConns = {}

	local function guardarOriginais()
		orig.ClockTime       = Lighting.ClockTime
		orig.Brightness      = Lighting.Brightness
		orig.FogEnd          = Lighting.FogEnd
		orig.FogStart        = Lighting.FogStart
		orig.Ambient         = Lighting.Ambient
		orig.OutdoorAmbient  = Lighting.OutdoorAmbient
		orig.GlobalShadows   = Lighting.GlobalShadows
	end

	local function desativarScriptsDeTempo()
		local palavras = {"day","night","time","cycle","clock","lighting","fog","atmosphere","weather","sun"}
		local containers = {Lighting, workspace, ReplicatedStorage, ReplicatedFirst}
		for _, c in ipairs(containers) do
			for _, s in ipairs(c:GetDescendants()) do
				if (s:IsA("Script") or s:IsA("LocalScript")) and not s.Disabled then
					local n = s.Name:lower()
					for _, kw in ipairs(palavras) do
						if n:find(kw, 1, true) then
							table.insert(origScripts, s)
							s.Disabled = true
							break
						end
					end
				end
			end
		end
		for _, s in ipairs(Lighting:GetDescendants()) do
			if (s:IsA("Script") or s:IsA("LocalScript")) and not s.Disabled then
				table.insert(origScripts, s)
				s.Disabled = true
			end
		end
	end

	-- ✅ Brilho reduzido (era 0.5 + 170,170,170 → agora 0.3 + 150,150,150)
	local function aplicarVisaoEstatica()
		Lighting.ClockTime = 14
		Lighting.Brightness = 0.3
		Lighting.Ambient = Color3.fromRGB(150, 150, 150)
		Lighting.OutdoorAmbient = Color3.fromRGB(150, 150, 150)
		Lighting.GlobalShadows = false
		Lighting.FogEnd = 100000
		Lighting.FogStart = 100000
	end

	local function iniciarVisao()
		if visionEnabled then return end
		visionEnabled = true
		guardarOriginais()
		origAtmospheres = {}
		for _, v in ipairs(Lighting:GetChildren()) do
			if v:IsA("Atmosphere") then
				table.insert(origAtmospheres, v)
				v.Parent = nil
			end
		end
		origScripts = {}
		desativarScriptsDeTempo()
		aplicarVisaoEstatica()
		table.insert(visConns, Lighting:GetPropertyChangedSignal("ClockTime"):Connect(function()
			if visionEnabled and Lighting.ClockTime ~= 14 then Lighting.ClockTime = 14 end
		end))
		table.insert(visConns, Lighting:GetPropertyChangedSignal("FogEnd"):Connect(function()
			if visionEnabled and Lighting.FogEnd < 90000 then Lighting.FogEnd = 100000 end
		end))
		table.insert(visConns, Lighting:GetPropertyChangedSignal("FogStart"):Connect(function()
			if visionEnabled and Lighting.FogStart < 90000 then Lighting.FogStart = 100000 end
		end))
		table.insert(visConns, Lighting.ChildAdded:Connect(function(ch)
			if visionEnabled and ch:IsA("Atmosphere") then
				table.insert(origAtmospheres, ch)
				ch.Parent = nil
			end
		end))
	end

	local function pararVisao()
		if not visionEnabled then return end
		visionEnabled = false
		for _, c in ipairs(visConns) do c:Disconnect() end
		visConns = {}
		if orig.ClockTime then
			Lighting.ClockTime      = orig.ClockTime
			Lighting.Brightness     = orig.Brightness
			Lighting.FogEnd         = orig.FogEnd
			Lighting.FogStart       = orig.FogStart
			Lighting.Ambient        = orig.Ambient
			Lighting.OutdoorAmbient = orig.OutdoorAmbient
			Lighting.GlobalShadows  = orig.GlobalShadows
		end
		for _, v in ipairs(origAtmospheres) do
			if v and v.Parent == nil then v.Parent = Lighting end
		end
		origAtmospheres = {}
		for _, s in ipairs(origScripts) do
			if s and s.Parent then s.Disabled = false end
		end
		origScripts = {}
	end

	local accVisFrame = createHorizontalFrame()

	local accBtn = Instance.new("TextButton")
	accBtn.Size = UDim2.new(0.5, -4, 1, 0)
	accBtn.BackgroundColor3 = PURPLE_OFF
	accBtn.Text = "Acelerar: OFF"
	accBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	accBtn.Font = Enum.Font.SourceSans
	accBtn.TextSize = 13
	accBtn.ZIndex = HIGH_ZINDEX
	accBtn.Parent = accVisFrame

	onClick(accBtn, function()
		if not holdBypassEnabled then
			accBtn.Text = "Acelerar: ON"
			accBtn.BackgroundColor3 = GREEN_ON
			task.spawn(function() pcall(ativarBypass) end)
		else
			accBtn.Text = "Acelerar: OFF"
			accBtn.BackgroundColor3 = PURPLE_OFF
			task.spawn(function() pcall(desativarBypass) end)
		end
	end)

	local visBtn = Instance.new("TextButton")
	visBtn.Size = UDim2.new(0.5, -4, 1, 0)
	visBtn.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
	visBtn.Text = "Visão: OFF"
	visBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
	visBtn.Font = Enum.Font.SourceSansBold
	visBtn.TextSize = 13
	visBtn.ZIndex = HIGH_ZINDEX
	visBtn.Parent = accVisFrame

	onClick(visBtn, function()
		if not visionEnabled then
			iniciarVisao()
			visBtn.Text = "Visão: ON"
			visBtn.BackgroundColor3 = GREEN_ON
		else
			pararVisao()
			visBtn.Text = "Visão: OFF"
			visBtn.BackgroundColor3 = Color3.fromRGB(255, 200, 0)
		end
	end)
end)

-- ================= CÂMERA + CHAT =================
safeRun(function()
	local thirdPersonEnabled = false
	local thirdPersonLoop

	local function startThirdPerson()
		if thirdPersonEnabled then return end
		thirdPersonEnabled = true
		thirdPersonLoop = task.spawn(function()
			while thirdPersonEnabled do
				local c = player.Character
				if c then
					local h = c:FindFirstChild("Humanoid")
					if h then
						camera.CameraType = Enum.CameraType.Custom
						camera.CameraSubject = h
						player.CameraMode = Enum.CameraMode.Classic
						player.CameraMinZoomDistance = 0.5
						player.CameraMaxZoomDistance = 9999
					end
				end
				task.wait(0.2)
			end
		end)
	end

	local function stopThirdPerson()
		thirdPersonEnabled = false
		if thirdPersonLoop then task.cancel(thirdPersonLoop) thirdPersonLoop = nil end
	end

	local camChatFrame = createHorizontalFrame()

	local camBtn = Instance.new("TextButton")
	camBtn.Size = UDim2.new(0.5, -4, 1, 0)
	camBtn.BackgroundColor3 = Color3.fromRGB(30, 144, 255)
	camBtn.Text = "3ª Pessoa"
	camBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	camBtn.Font = Enum.Font.SourceSans
	camBtn.TextSize = 13
	camBtn.ZIndex = HIGH_ZINDEX
	camBtn.Parent = camChatFrame

	onClick(camBtn, function()
		if not thirdPersonEnabled then
			startThirdPerson()
			camBtn.Text = "3ª Pessoa: ON"
			camBtn.BackgroundColor3 = GREEN_ON
		else
			stopThirdPerson()
			camBtn.Text = "3ª Pessoa"
			camBtn.BackgroundColor3 = Color3.fromRGB(30, 144, 255)
		end
	end)

	local chatEnabled = true
	local chatBtn = Instance.new("TextButton")
	chatBtn.Size = UDim2.new(0.5, -4, 1, 0)
	chatBtn.BackgroundColor3 = GREEN_ON
	chatBtn.Text = "Chat: ON"
	chatBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	chatBtn.Font = Enum.Font.SourceSans
	chatBtn.TextSize = 13
	chatBtn.ZIndex = HIGH_ZINDEX
	chatBtn.Parent = camChatFrame

	onClick(chatBtn, function()
		chatEnabled = not chatEnabled
		pcall(function() StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Chat, chatEnabled) end)
		pcall(function()
			local tcs = game:GetService("TextChatService")
			if tcs.ChatWindowConfiguration then tcs.ChatWindowConfiguration.Enabled = chatEnabled end
		end)
		chatBtn.Text = chatEnabled and "Chat: ON" or "Chat: OFF"
		chatBtn.BackgroundColor3 = chatEnabled and GREEN_ON or RED_OFF
	end)
end)

-- ================= NOCLIP (com bypass) + TWISTED ESP =================
safeRun(function()
	local noclipEnabled = false
	local noclipConns = {}
	local noclipLastCFrame = nil
	local noclipStopCF = false

	local function applyNoclip()
		if not noclipEnabled then return end
		local char = player.Character
		if not char then return end
		for _, part in ipairs(char:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
				part.CanQuery = false
				part.CanTouch = false
			end
		end
	end

	local function startBypass()
		if not noclipEnabled then return end
		local char = player.Character
		if not char then return end
		local root = char:FindFirstChild("HumanoidRootPart")
		if not root then return end

		table.insert(noclipConns, RunService.Heartbeat:Connect(function()
			if not noclipEnabled or noclipStopCF then return end
			local c = player.Character
			local r = c and c:FindFirstChild("HumanoidRootPart")
			if r then noclipLastCFrame = r.CFrame end
		end))

		table.insert(noclipConns, root:GetPropertyChangedSignal("CFrame"):Connect(function()
			if not noclipEnabled or noclipStopCF then return end
			if noclipLastCFrame then
				noclipStopCF = true
				root.CFrame = noclipLastCFrame
				RunService.Heartbeat:Wait()
				noclipStopCF = false
			end
		end))

		table.insert(noclipConns, RunService.Stepped:Connect(function()
			applyNoclip()
		end))

		table.insert(noclipConns, RunService.Heartbeat:Connect(function()
			if noclipEnabled then applyNoclip() end
		end))
	end

	local function startNoclip()
		if noclipEnabled then return end
		noclipEnabled = true
		noclipLastCFrame = nil
		noclipStopCF = false
		applyNoclip()
		startBypass()

		table.insert(noclipConns, player.CharacterAdded:Connect(function()
			if not noclipEnabled then return end
			task.wait(0.1)
			applyNoclip()
			startBypass()
		end))
		table.insert(noclipConns, player:GetPropertyChangedSignal("Character"):Connect(function()
			if not noclipEnabled then return end
			task.defer(function()
				applyNoclip()
				startBypass()
			end)
		end))

		table.insert(noclipConns, workspace.DescendantAdded:Connect(function(inst)
			if not noclipEnabled then return end
			if not inst:IsA("BasePart") then return end
			local char = player.Character
			if char and inst:IsDescendantOf(char) then
				inst.CanCollide = false
				inst.CanQuery = false
				inst.CanTouch = false
			end
		end))
	end

	local function stopNoclip()
		if not noclipEnabled then return end
		noclipEnabled = false
		noclipLastCFrame = nil
		noclipStopCF = false
		for _, c in ipairs(noclipConns) do
			pcall(function() c:Disconnect() end)
		end
		noclipConns = {}
		local char = player.Character
		if char then
			for _, part in ipairs(char:GetDescendants()) do
				if part:IsA("BasePart") then
					part.CanCollide = true
					part.CanQuery = true
					part.CanTouch = true
				end
			end
		end
	end

	local TWISTED_COLOR  = Color3.fromRGB(255, 40, 40)
	local TWISTED_TAGS   = { "Twisted", "Blinker", "Generator" }
	local twistedEnabled = false
	local twistedConns   = {}
	local twistedHighlights = {}

	local function isPlayerCharacter(model)
		if not model then return false end
		if not model:IsA("Model") then return false end
		if Players:GetPlayerFromCharacter(model) then return true end
		local parentName = model.Parent and model.Parent.Name
		if parentName == "Players" or parentName == "Characters"
			or parentName == "PlayerCharacters" then
			return true
		end
		for _, p in ipairs(Players:GetPlayers()) do
			if p.Name == model.Name then return true end
			if p.Character and p.Character == model then return true end
		end
		return false
	end

	local function containsTwist(s)
		if not s then return false end
		local low = string.lower(tostring(s))
		return string.find(low, "twist", 1, true) ~= nil
			or string.find(low, "blink", 1, true) ~= nil
			or string.find(low, "generator", 1, true) ~= nil
	end

	local function isTwistedModel(model)
		if not model or not model.Parent then return false end
		if not (model:IsA("Model") or model:IsA("BasePart")) then return false end
		if model:IsA("Model") and isPlayerCharacter(model) then return false end
		for _, tag in ipairs(TWISTED_TAGS) do
			if CollectionService:HasTag(model, tag) then return true end
		end
		if containsTwist(model.Name) then return true end
		local hum = model:FindFirstChildOfClass("Humanoid")
		if hum and containsTwist(hum.DisplayName) then return true end
		for attrName, attrVal in pairs(model:GetAttributes()) do
			if containsTwist(attrName) then return true end
			if type(attrVal) == "string" and containsTwist(attrVal) then return true end
		end
		return false
	end

	local function resolveTarget(inst)
		if not inst or not inst.Parent then return nil end
		if inst:IsA("Model") then
			for _, c in ipairs(inst:GetChildren()) do
				if c:IsA("BasePart") then return inst end
			end
			local parentModel = inst:FindFirstAncestorOfClass("Model")
			if parentModel then return parentModel end
			return nil
		end
		if inst:IsA("BasePart") then
			return inst:FindFirstAncestorOfClass("Model")
		end
		return nil
	end

	local function addTwistedHighlight(model)
		if not model or twistedHighlights[model] then return end
		if not model:IsA("Model") then return end
		if isPlayerCharacter(model) then return end
		local h = Instance.new("Highlight")
		h.FillColor          = TWISTED_COLOR
		h.OutlineColor       = TWISTED_COLOR
		h.FillTransparency   = 0.35
		h.OutlineTransparency= 0
		h.DepthMode          = Enum.HighlightDepthMode.AlwaysOnTop
		h.Adornee            = model
		h.Parent             = model
		twistedHighlights[model] = h
	end

	local function removeTwistedHighlight(model)
		if twistedHighlights[model] then
			twistedHighlights[model]:Destroy()
			twistedHighlights[model] = nil
		end
	end

	local function onTaggedInstanceAdded(inst)
		if not twistedEnabled then return end
		local target = resolveTarget(inst)
		if target and isTwistedModel(target) then
			addTwistedHighlight(target)
		end
	end

	local function onTaggedInstanceRemoved(inst)
		local target = resolveTarget(inst)
		if target then
			local stillTwisted = false
			for _, tag in ipairs(TWISTED_TAGS) do
				if CollectionService:HasTag(target, tag) then
					stillTwisted = true
					break
				end
			end
			if not stillTwisted then
				local anyPartHasTag = false
				for _, p in ipairs(target:GetDescendants()) do
					for _, tag in ipairs(TWISTED_TAGS) do
						if CollectionService:HasTag(p, tag) then
							anyPartHasTag = true
							break
						end
					end
					if anyPartHasTag then break end
				end
				if not anyPartHasTag then
					removeTwistedHighlight(target)
				end
			end
		end
	end

	local function startTwisted()
		if twistedEnabled then return end
		twistedEnabled = true
		for _, tag in ipairs(TWISTED_TAGS) do
			for _, inst in ipairs(CollectionService:GetTagged(tag)) do
				local target = resolveTarget(inst)
				if target and isTwistedModel(target) then
					addTwistedHighlight(target)
				end
			end
		end
		for _, tag in ipairs(TWISTED_TAGS) do
			table.insert(twistedConns, CollectionService:GetInstanceAddedSignal(tag):Connect(onTaggedInstanceAdded))
			table.insert(twistedConns, CollectionService:GetInstanceRemovedSignal(tag):Connect(onTaggedInstanceRemoved))
		end
		table.insert(twistedConns, workspace.DescendantAdded:Connect(function(obj)
			if not twistedEnabled then return end
			if obj:IsA("Model") and isTwistedModel(obj) then
				addTwistedHighlight(obj)
			elseif obj:IsA("Humanoid") then
				local m = obj.Parent
				if m and m:IsA("Model") and isTwistedModel(m) then
					addTwistedHighlight(m)
				end
			end
		end))
		task.spawn(function()
			local count = 0
			for _, obj in ipairs(workspace:GetDescendants()) do
				if not twistedEnabled then break end
				if obj:IsA("Model") and isTwistedModel(obj) then
					addTwistedHighlight(obj)
				end
				count = count + 1
				if count % 1000 == 0 then task.wait() end
			end
		end)
		table.insert(twistedConns, Players.PlayerAdded:Connect(function(plr)
			if not twistedEnabled then return end
			plr.CharacterAdded:Connect(function(char)
				if not twistedEnabled then return end
				if twistedHighlights[char] then
					removeTwistedHighlight(char)
				end
			end)
		end))
	end

	local function stopTwisted()
		if not twistedEnabled then return end
		twistedEnabled = false
		for _, c in ipairs(twistedConns) do c:Disconnect() end
		twistedConns = {}
		for m in pairs(twistedHighlights) do
			removeTwistedHighlight(m)
		end
	end

	local rowFrame = createHorizontalFrame()

	local noclipBtn = Instance.new("TextButton")
	noclipBtn.Size = UDim2.new(0.5, -4, 1, 0)
	noclipBtn.BackgroundColor3 = PURPLE_OFF
	noclipBtn.Text = "Noclip: OFF"
	noclipBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	noclipBtn.Font = Enum.Font.SourceSans
	noclipBtn.TextSize = 13
	noclipBtn.ZIndex = HIGH_ZINDEX
	noclipBtn.Parent = rowFrame

	onClick(noclipBtn, function()
		if not noclipEnabled then
			startNoclip()
			noclipBtn.Text = "Noclip: ON"
			noclipBtn.BackgroundColor3 = GREEN_ON
		else
			stopNoclip()
			noclipBtn.Text = "Noclip: OFF"
			noclipBtn.BackgroundColor3 = PURPLE_OFF
		end
	end)

	local twistedBtn = Instance.new("TextButton")
	twistedBtn.Size = UDim2.new(0.5, -4, 1, 0)
	twistedBtn.BackgroundColor3 = RED_OFF
	twistedBtn.Text = "ESP Especial: OFF"
	twistedBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	twistedBtn.Font = Enum.Font.SourceSans
	twistedBtn.TextSize = 13
	twistedBtn.ZIndex = HIGH_ZINDEX
	twistedBtn.Parent = rowFrame

	onClick(twistedBtn, function()
		if not twistedEnabled then
			startTwisted()
			twistedBtn.Text = "ESP Especial: ON"
			twistedBtn.BackgroundColor3 = GREEN_ON
		else
			stopTwisted()
			twistedBtn.Text = "ESP Especial: OFF"
			twistedBtn.BackgroundColor3 = RED_OFF
		end
	end)
end)

-- ================= BOLINHA DE AÇÃO + LOCK-ON =================
safeRun(function()
	local ACTION_HOLD_TIME = 1.0
	local BALL_SIZE        = 60
	local HALF_BALL        = BALL_SIZE * 0.5
	local ProximityPromptService = game:GetService("ProximityPromptService")

	local actionBall = Instance.new("TextButton")
	actionBall.Size = UDim2.new(0, BALL_SIZE, 0, BALL_SIZE)
	actionBall.Position = UDim2.new(0.5, -HALF_BALL, 0.35, -HALF_BALL)
	actionBall.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	actionBall.BackgroundTransparency = 0.7
	actionBall.Text = ""
	actionBall.AutoButtonColor = false
	actionBall.Visible = false
	actionBall.ZIndex = HIGH_ZINDEX_BALL + 1
	actionBall.Parent = gui

	local ballCorner = Instance.new("UICorner")
	ballCorner.CornerRadius = UDim.new(1, 0)
	ballCorner.Parent = actionBall

	local ballStroke = Instance.new("UIStroke")
	ballStroke.Color = Color3.fromRGB(30, 144, 255)
	ballStroke.Thickness = 4
	ballStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	ballStroke.Parent = actionBall

	local inputActive = nil
	local inDragMode = false
	local holdThread = nil
	local dragStartPos = nil
	local ballStartPos = nil

	local visiblePrompts = {}

	pcall(function()
		ProximityPromptService.PromptShown:Connect(function(p)
			if p then visiblePrompts[p] = true end
		end)
		ProximityPromptService.PromptHidden:Connect(function(p)
			if p then visiblePrompts[p] = nil end
		end)
	end)

	local function pruneVisible()
		for p in pairs(visiblePrompts) do
			if not p or not p.Parent or not p.Enabled then
				visiblePrompts[p] = nil
			end
		end
	end

	local function fireNearestToScreenCenter()
		pruneVisible()
		local viewport = camera.ViewportSize
		local cx = viewport.X * 0.5
		local cy = viewport.Y * 0.5

		local function scorePrompt(prompt)
			if not prompt.Enabled or not prompt.Parent then return nil end
			local adornee = prompt.Parent
			local pos
			if adornee:IsA("BasePart") then
				pos = adornee.Position
			elseif adornee:IsA("Attachment") then
				pos = adornee.WorldPosition
			end
			if not pos then return nil end
			local sp = camera:WorldToViewportPoint(pos)
			if sp.Z <= 0 then return nil end
			local dx = sp.X - cx
			local dy = sp.Y - cy
			return dx*dx + dy*dy
		end

		local nearest = nil
		local bestScore = math.huge

		for p in pairs(visiblePrompts) do
			local s = scorePrompt(p)
			if s and s < bestScore then
				bestScore = s
				nearest = p
			end
		end
		if not nearest then
			for p in pairs(allPrompts) do
				local s = scorePrompt(p)
				if s and s < bestScore then
					bestScore = s
					nearest = p
				end
			end
		end
		if nearest then
			if type(fireproximityprompt) == "function" then
				pcall(fireproximityprompt, nearest)
			else
				pcall(function()
					nearest:InputHoldBegin()
					task.wait(0.05)
					nearest:InputHoldEnd()
				end)
			end
		end
	end

	actionBall.InputBegan:Connect(function(input)
		pcall(function()
			if input.UserInputType ~= Enum.UserInputType.Touch then return end
			if inputActive then return end
			local screenSize = camera.ViewportSize
			local absX = actionBall.Position.X.Scale * screenSize.X + actionBall.Position.X.Offset
			local absY = actionBall.Position.Y.Scale * screenSize.Y + actionBall.Position.Y.Offset
			actionBall.Position = UDim2.new(0, absX, 0, absY)
			inputActive = input
			inDragMode = false
			dragStartPos = input.Position
			ballStartPos = actionBall.Position
			local thisInput = input
			holdThread = task.delay(ACTION_HOLD_TIME, function()
				if inputActive == thisInput then
					inDragMode = true
					ballStroke.Thickness = 6
					ballStroke.Color = Color3.fromRGB(0, 100, 255)
				end
			end)
		end)
	end)

	UserInputService.InputChanged:Connect(function(input)
		pcall(function()
			if input ~= inputActive then return end
			if not inDragMode then return end
			if input.UserInputType ~= Enum.UserInputType.Touch then return end
			local screenSize = camera.ViewportSize
			local delta = input.Position - dragStartPos
			local absX = ballStartPos.X.Offset + delta.X
			local absY = ballStartPos.Y.Offset + delta.Y
			absX = math.clamp(absX, 0, screenSize.X - BALL_SIZE)
			absY = math.clamp(absY, 0, screenSize.Y - BALL_SIZE)
			actionBall.Position = UDim2.new(0, absX, 0, absY)
		end)
	end)

	UserInputService.InputEnded:Connect(function(input)
		pcall(function()
			if input ~= inputActive then return end
			if holdThread then
				pcall(task.cancel, holdThread)
				holdThread = nil
			end
			local wasDrag = inDragMode
			if wasDrag then
				ballStroke.Thickness = 4
				ballStroke.Color = Color3.fromRGB(30, 144, 255)
			else
				fireNearestToScreenCenter()
			end
			inputActive = nil
			inDragMode = false
		end)
	end)

	local function startLockOn()
		local LO_Players         = game:GetService("Players")
		local LO_RunService      = game:GetService("RunService")
		local LO_UserInputService= game:GetService("UserInputService")
		local LO_LocalPlayer     = LO_Players.LocalPlayer
		local LO_Camera          = workspace.CurrentCamera

		local MODE = "CAMERA"
		local TARGET = nil
		local FOLLOW_DISTANCE = 14
		local FOLLOW_HEIGHT = 3
		local OBSTRUCTION_TRANSPARENCY = 0.70
		local modifiedParts = {}

		local function getHRP(char) return char and char:FindFirstChild("HumanoidRootPart") end
		local function getTargetPart(char)
			return char:FindFirstChild("UpperTorso")
				or char:FindFirstChild("Torso")
				or char:FindFirstChild("HumanoidRootPart")
		end

		local function getClosestToCenter()
			local closest = nil
			local shortest = math.huge
			local screenCenter = Vector2.new(
				LO_Camera.ViewportSize.X / 2,
				LO_Camera.ViewportSize.Y / 2
			)
			for _, plr in pairs(LO_Players:GetPlayers()) do
				if plr ~= LO_LocalPlayer and plr.Character then
					local part = getTargetPart(plr.Character)
					if part then
						local pos, onScreen = LO_Camera:WorldToViewportPoint(part.Position)
						if onScreen then
							local dist = (Vector2.new(pos.X, pos.Y) - screenCenter).Magnitude
							if dist < shortest then
								shortest = dist
								closest = plr
							end
						end
					end
				end
			end
			return closest
		end

		local function restoreAllParts()
			for part in pairs(modifiedParts) do
				if part and part.Parent then
					part.LocalTransparencyModifier = 0
				end
			end
			modifiedParts = {}
		end

		local function applyObstructionTransparency(camPos, playerPos, ignoreList)
			local castPoints = {camPos, playerPos}
			local parts = LO_Camera:GetPartsObscuringTarget(castPoints, ignoreList)
			restoreAllParts()
			for _, part in ipairs(parts) do
				if part:IsA("BasePart") then
					part.LocalTransparencyModifier = OBSTRUCTION_TRANSPARENCY
					modifiedParts[part] = true
				end
			end
		end

		local renderConn = LO_RunService.RenderStepped:Connect(function()
			local myChar = LO_LocalPlayer.Character
			local myHRP = getHRP(myChar)
			if not myHRP then
				restoreAllParts()
				return
			end
			if not TARGET or not TARGET.Character or not getTargetPart(TARGET.Character) then
				TARGET = getClosestToCenter()
				if MODE == "CAMERA" and not TARGET then
					LO_Camera.CameraType = Enum.CameraType.Custom
					restoreAllParts()
				end
				if MODE == "CHARACTER" and myChar:FindFirstChild("Humanoid") then
					myChar.Humanoid.AutoRotate = true
				end
				return
			end
			local targetPart = getTargetPart(TARGET.Character)
			if not targetPart then return end
			local playerPos = myHRP.Position
			local targetPoint = targetPart.Position
			if MODE == "CAMERA" then
				LO_Camera.CameraType = Enum.CameraType.Scriptable
				local flatDir = Vector3.new(
					targetPoint.X - playerPos.X,
					0,
					targetPoint.Z - playerPos.Z
				)
				if flatDir.Magnitude < 0.01 then
					flatDir = Vector3.new(0, 0, -1)
				else
					flatDir = flatDir.Unit
				end
				local camPos = playerPos - (flatDir * FOLLOW_DISTANCE) + Vector3.new(0, FOLLOW_HEIGHT, 0)
				LO_Camera.CFrame = CFrame.lookAt(camPos, targetPoint, Vector3.new(0, 1, 0))
				local ignoreList = {myChar, TARGET.Character}
				applyObstructionTransparency(LO_Camera.CFrame.Position, playerPos, ignoreList)
			elseif MODE == "CHARACTER" then
				restoreAllParts()
				if LO_Camera.CameraType ~= Enum.CameraType.Custom then
					LO_Camera.CameraType = Enum.CameraType.Custom
					if myChar:FindFirstChild("Humanoid") then
						LO_Camera.CameraSubject = myChar.Humanoid
					end
				end
				local humanoid = myChar:FindFirstChild("Humanoid")
				if humanoid then humanoid.AutoRotate = false end
				local lookAtPos = Vector3.new(targetPoint.X, myHRP.Position.Y, targetPoint.Z)
				local dir = (lookAtPos - myHRP.Position)
				if dir.Magnitude > 0.01 then
					myHRP.CFrame = CFrame.lookAt(myHRP.Position, lookAtPos)
				end
			else
				restoreAllParts()
			end
		end)

		local coreGui = game:GetService("CoreGui")
		local lockGui = Instance.new("ScreenGui")
		lockGui.Name = "LockGUI"
		lockGui.ResetOnSpawn = false
		lockGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
		lockGui.Parent = coreGui

		local lockFrame = Instance.new("Frame")
		lockFrame.Size = UDim2.new(0, 220, 0, 45)
		lockFrame.Position = UDim2.new(0, 20, 0.5, -22)
		lockFrame.BackgroundTransparency = 1
		lockFrame.Active = true
		lockFrame.Selectable = false
		lockFrame.Parent = lockGui

		local blocker = Instance.new("Frame")
		blocker.Size = UDim2.new(1, 0, 1, 0)
		blocker.BackgroundTransparency = 1
		blocker.Active = true
		blocker.ZIndex = 1
		blocker.Parent = lockFrame

		local dragWidth = 30
		local dragBox = Instance.new("Frame")
		dragBox.Size = UDim2.new(0, dragWidth, 1, 0)
		dragBox.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
		dragBox.Active = true
		dragBox.ZIndex = 2
		dragBox.Parent = lockFrame

		local dragCorner = Instance.new("UICorner")
		dragCorner.CornerRadius = UDim.new(0, 10)
		dragCorner.Parent = dragBox

		local btn1 = Instance.new("TextButton")
		btn1.Size = UDim2.new(0, 85, 1, -6)
		btn1.Position = UDim2.new(0, dragWidth + 4, 0, 3)
		btn1.BackgroundTransparency = 1
		btn1.TextScaled = true
		btn1.ZIndex = 2
		btn1.Active = true
		btn1.Parent = lockFrame

		local btn1Corner = Instance.new("UICorner")
		btn1Corner.CornerRadius = UDim.new(0, 8)
		btn1Corner.Parent = btn1

		local btn1Stroke = Instance.new("UIStroke")
		btn1Stroke.Parent = btn1
		btn1Stroke.Thickness = 1.5
		btn1Stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

		local btn2 = Instance.new("TextButton")
		btn2.Size = UDim2.new(0, 85, 1, -6)
		btn2.Position = UDim2.new(0, dragWidth + 4 + 85 + 4, 0, 3)
		btn2.BackgroundTransparency = 1
		btn2.TextScaled = true
		btn2.ZIndex = 2
		btn2.Active = true
		btn2.Parent = lockFrame

		local btn2Corner = Instance.new("UICorner")
		btn2Corner.CornerRadius = UDim.new(0, 8)
		btn2Corner.Parent = btn2

		local btn2Stroke = Instance.new("UIStroke")
		btn2Stroke.Parent = btn2
		btn2Stroke.Thickness = 1.5
		btn2Stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

		local function updateVisual()
			if MODE == "CAMERA" then
				btn1.Text = "CAM: ON"
				btn1.TextColor3 = Color3.fromRGB(0, 255, 100)
				btn1Stroke.Color = Color3.fromRGB(0, 255, 100)
			else
				btn1.Text = "CAM: OFF"
				btn1.TextColor3 = Color3.fromRGB(150, 150, 150)
				btn1Stroke.Color = Color3.fromRGB(150, 150, 150)
			end
			if MODE == "CHARACTER" then
				btn2.Text = "CHAR: ON"
				btn2.TextColor3 = Color3.fromRGB(255, 200, 0)
				btn2Stroke.Color = Color3.fromRGB(255, 200, 0)
			else
				btn2.Text = "CHAR: OFF"
				btn2.TextColor3 = Color3.fromRGB(150, 150, 150)
				btn2Stroke.Color = Color3.fromRGB(150, 150, 150)
			end
		end

		updateVisual()

		btn1.MouseButton1Click:Connect(function()
			if MODE == "CAMERA" then
				MODE = "OFF"
				LO_Camera.CameraType = Enum.CameraType.Custom
				restoreAllParts()
				if LO_LocalPlayer.Character and LO_LocalPlayer.Character:FindFirstChild("Humanoid") then
					LO_LocalPlayer.Character.Humanoid.AutoRotate = true
				end
			else
				MODE = "CAMERA"
			end
			TARGET = nil
			updateVisual()
		end)

		btn2.MouseButton1Click:Connect(function()
			if MODE == "CHARACTER" then
				MODE = "OFF"
				LO_Camera.CameraType = Enum.CameraType.Custom
				restoreAllParts()
				if LO_LocalPlayer.Character and LO_LocalPlayer.Character:FindFirstChild("Humanoid") then
					LO_LocalPlayer.Character.Humanoid.AutoRotate = true
				end
			else
				MODE = "CHARACTER"
			end
			TARGET = nil
			updateVisual()
		end)

		local dragging = false
		local dragStart
		local startPos
		local dragInput = nil

		dragBox.InputBegan:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1
				or input.UserInputType == Enum.UserInputType.Touch then
				dragging = true
				dragStart = input.Position
				startPos = lockFrame.Position
				if input.UserInputType == Enum.UserInputType.Touch then
					dragInput = input
				end
			end
		end)

		dragBox.InputEnded:Connect(function(input)
			if input.UserInputType == Enum.UserInputType.MouseButton1 then
				dragging = false
			elseif input.UserInputType == Enum.UserInputType.Touch and input == dragInput then
				dragging = false
				dragInput = nil
			end
		end)

		local dragConn = LO_UserInputService.InputChanged:Connect(function(input)
			if not dragging then return end
			if input.UserInputType == Enum.UserInputType.MouseMovement
				or (input.UserInputType == Enum.UserInputType.Touch and input == dragInput) then
				local delta = input.Position - dragStart
				lockFrame.Position = UDim2.new(
					startPos.X.Scale, startPos.X.Offset + delta.X,
					startPos.Y.Scale, startPos.Y.Offset + delta.Y
				)
			end
		end)

		return function()
			pcall(function() renderConn:Disconnect() end)
			pcall(function() dragConn:Disconnect() end)
			pcall(function() lockGui:Destroy() end)
			pcall(restoreAllParts)
			pcall(function()
				LO_Camera.CameraType = Enum.CameraType.Custom
				if LO_LocalPlayer.Character then
					local hum = LO_LocalPlayer.Character:FindFirstChild("Humanoid")
					if hum then hum.AutoRotate = true end
				end
			end)
		end
	end

	local rowFrame = createHorizontalFrame()

	local actionBtn = Instance.new("TextButton")
	actionBtn.Size = UDim2.new(0.5, -4, 1, 0)
	actionBtn.BackgroundColor3 = GREY_OFF
	actionBtn.Text = "Bolinha: OFF"
	actionBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	actionBtn.Font = Enum.Font.SourceSans
	actionBtn.TextSize = 12
	actionBtn.TextWrapped = true
	actionBtn.ZIndex = HIGH_ZINDEX
	actionBtn.Parent = rowFrame

	onClick(actionBtn, function()
		actionBall.Visible = not actionBall.Visible
		if actionBall.Visible then
			actionBtn.Text = "Bolinha: ON"
			actionBtn.BackgroundColor3 = GREEN_ON
		else
			actionBtn.Text = "Bolinha: OFF"
			actionBtn.BackgroundColor3 = GREY_OFF
		end
	end)

	local lockOnEnabled = false
	local lockCleanup = nil

	local lockBtn = Instance.new("TextButton")
	lockBtn.Size = UDim2.new(0.5, -4, 1, 0)
	lockBtn.BackgroundColor3 = GREY_OFF
	lockBtn.Text = "Lock-On: OFF"
	lockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
	lockBtn.Font = Enum.Font.SourceSans
	lockBtn.TextSize = 12
	lockBtn.TextWrapped = true
	lockBtn.ZIndex = HIGH_ZINDEX
	lockBtn.Parent = rowFrame

	onClick(lockBtn, function()
		if not lockOnEnabled then
			lockOnEnabled = true
			lockBtn.Text = "Lock-On: ON"
			lockBtn.BackgroundColor3 = GREEN_ON
			lockCleanup = startLockOn()
		else
			lockOnEnabled = false
			lockBtn.Text = "Lock-On: OFF"
			lockBtn.BackgroundColor3 = GREY_OFF
			if lockCleanup then
				pcall(lockCleanup)
				lockCleanup = nil
			end
		end
	end)
end)

-- Ajuste final do canvas
task.defer(function()
	task.wait(0.3)
	scrollFrame.CanvasSize = UDim2.new(0, 0, 0, uiList.AbsoluteContentSize.Y + 20)
end)
