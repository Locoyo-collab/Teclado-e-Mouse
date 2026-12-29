-- Overlay WASD + Space + Mouse (canto inferior esquerdo, compacto, sem scroll)
-- Coloque este LocalScript em StarterPlayerScripts

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if playerGui:FindFirstChild("KeyMouseOverlay") then
	playerGui.KeyMouseOverlay:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "KeyMouseOverlay"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 50
screenGui.Parent = playerGui

local root = Instance.new("Frame")
root.Name = "Root"
root.AnchorPoint = Vector2.new(0, 1)
root.Position = UDim2.new(0, 20, 1, -20)
root.Size = UDim2.new(0, 154, 0, 188)
root.BackgroundTransparency = 1
root.Parent = screenGui

local layout = Instance.new("UIListLayout")
layout.FillDirection = Enum.FillDirection.Vertical
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.VerticalAlignment = Enum.VerticalAlignment.Bottom
layout.Padding = UDim.new(0, 3) -- bem colado entre WASD, SPACE e cliques
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = root

-- Visual transparente em repouso e branco ao clicar
local COLOR_IDLE = Color3.fromRGB(18, 20, 26)
local BG_TRANS_IDLE = 0.78

local COLOR_ACTIVE = Color3.fromRGB(255, 255, 255)
local BG_TRANS_ACTIVE = 0.12

local STROKE_IDLE = Color3.fromRGB(255, 255, 255)
local STROKE_TRANS_IDLE = 0.72

local STROKE_ACTIVE = Color3.fromRGB(255, 255, 255)
local STROKE_TRANS_ACTIVE = 0.05

local TEXT_IDLE = Color3.fromRGB(240, 244, 250)
local TEXT_ACTIVE = Color3.fromRGB(20, 22, 28)

local TWEEN_PRESS = TweenInfo.new(0.05, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local TWEEN_RELEASE = TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

local keyFrames = {}
local mouseFrames = {}

local function criarTecla(parent, label, pos, size, textSize)
	local frame = Instance.new("Frame")
	frame.Name = label
	frame.Position = pos
	frame.Size = size
	frame.BackgroundColor3 = COLOR_IDLE
	frame.BackgroundTransparency = BG_TRANS_IDLE
	frame.BorderSizePixel = 0
	frame.ClipsDescendants = true
	frame.Parent = parent

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 7)
	corner.Parent = frame

	local stroke = Instance.new("UIStroke")
	stroke.Color = STROKE_IDLE
	stroke.Thickness = 1.1
	stroke.Transparency = STROKE_TRANS_IDLE
	stroke.Parent = frame

	local text = Instance.new("TextLabel")
	text.Size = UDim2.new(1, 0, 1, 0)
	text.BackgroundTransparency = 1
	text.Font = Enum.Font.GothamBold
	text.Text = label
	text.TextColor3 = TEXT_IDLE
	text.TextTransparency = 0.08
	text.TextSize = textSize or 15
	text.ZIndex = 2
	text.Parent = frame

	return frame, stroke, text
end

-- 1) Bloco WASD (um pouco menor)
local keyW = 46
local keyH = 46
local gap = 4
local totalW = keyW * 3 + gap * 2 -- 146

local wasdContainer = Instance.new("Frame")
wasdContainer.Name = "WASD"
wasdContainer.LayoutOrder = 1
wasdContainer.Size = UDim2.new(0, totalW, 0, keyH * 2 + gap)
wasdContainer.BackgroundTransparency = 1
wasdContainer.Parent = root

local defs = {
	{ code = Enum.KeyCode.W, label = "W", x = keyW + gap, y = 0 },
	{ code = Enum.KeyCode.A, label = "A", x = 0, y = keyH + gap },
	{ code = Enum.KeyCode.S, label = "S", x = keyW + gap, y = keyH + gap },
	{ code = Enum.KeyCode.D, label = "D", x = (keyW + gap) * 2, y = keyH + gap },
}

for _, d in ipairs(defs) do
	local frame, stroke, text = criarTecla(
		wasdContainer,
		d.label,
		UDim2.new(0, d.x, 0, d.y),
		UDim2.new(0, keyW, 0, keyH),
		15
	)
	keyFrames[d.code] = { frame = frame, stroke = stroke, text = text, def = d }
end

-- 2) Barra SPACE (colada no WASD e nos cliques)
local spaceFrame, spaceStroke, spaceText = criarTecla(
	root,
	"SPACE",
	UDim2.new(0, 0, 0, 0),
	UDim2.new(0, totalW, 0, 28),
	11
)
spaceFrame.LayoutOrder = 2
keyFrames[Enum.KeyCode.Space] = { frame = spaceFrame, stroke = spaceStroke, text = spaceText }

-- 3) Cliques do Mouse: LMB - RMB lado a lado (sem scroll)
local btnRow = Instance.new("Frame")
btnRow.Name = "Buttons"
btnRow.LayoutOrder = 3
btnRow.Size = UDim2.new(0, totalW, 0, 44)
btnRow.BackgroundTransparency = 1
btnRow.Parent = root

local function criarBotaoMouse(name, labelText, pos, size)
	local frame = Instance.new("Frame")
	frame.Name = name
	frame.Position = pos
	frame.Size = size
	frame.BackgroundColor3 = COLOR_IDLE
	frame.BackgroundTransparency = BG_TRANS_IDLE
	frame.BorderSizePixel = 0
	frame.ClipsDescendants = true
	frame.Parent = btnRow

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 7)
	corner.Parent = frame

	local stroke = Instance.new("UIStroke")
	stroke.Color = STROKE_IDLE
	stroke.Thickness = 1.1
	stroke.Transparency = STROKE_TRANS_IDLE
	stroke.Parent = frame

	local text = Instance.new("TextLabel")
	text.Size = UDim2.new(1, 0, 1, 0)
	text.BackgroundTransparency = 1
	text.Font = Enum.Font.GothamBold
	text.Text = labelText
	text.TextColor3 = TEXT_IDLE
	text.TextTransparency = 0.08
	text.TextSize = 12
	text.ZIndex = 2
	text.Parent = frame

	return frame, stroke, text
end

local lmbFrame, lmbStroke, lmbText = criarBotaoMouse(
	"LMB",
	"LMB",
	UDim2.new(0, 0, 0, 0),
	UDim2.new(0.5, -2, 1, 0)
)

local rmbFrame, rmbStroke, rmbText = criarBotaoMouse(
	"RMB",
	"RMB",
	UDim2.new(0.5, 2, 0, 0),
	UDim2.new(0.5, -2, 1, 0)
)

mouseFrames[Enum.UserInputType.MouseButton1] = { frame = lmbFrame, stroke = lmbStroke, text = lmbText }
mouseFrames[Enum.UserInputType.MouseButton2] = { frame = rmbFrame, stroke = rmbStroke, text = rmbText }

-- Ripple branco sutil
local function dispararRipple(container)
	local ripple = Instance.new("Frame")
	ripple.AnchorPoint = Vector2.new(0.5, 0.5)
	ripple.Position = UDim2.new(0.5, 0, 0.5, 0)
	ripple.Size = UDim2.new(0, 6, 0, 6)
	ripple.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	ripple.BackgroundTransparency = 0.45
	ripple.BorderSizePixel = 0
	ripple.ZIndex = 5
	ripple.Parent = container

	local rc = Instance.new("UICorner")
	rc.CornerRadius = UDim.new(1, 0)
	rc.Parent = ripple

	local tween = TweenService:Create(
		ripple,
		TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
		{ Size = UDim2.new(2.2, 0, 2.2, 0), BackgroundTransparency = 1 }
	)
	tween:Play()
	tween.Completed:Connect(function()
		ripple:Destroy()
	end)
end

local function setKeyState(keyCode, pressed)
	local data = keyFrames[keyCode]
	if not data then return end

	if pressed then
		local props = {
			BackgroundColor3 = COLOR_ACTIVE,
			BackgroundTransparency = BG_TRANS_ACTIVE,
		}
		if data.def then
			props.Position = UDim2.new(0, data.def.x, 0, data.def.y + 2)
		end
		TweenService:Create(data.frame, TWEEN_PRESS, props):Play()
		TweenService:Create(data.stroke, TWEEN_PRESS, {
			Color = STROKE_ACTIVE,
			Transparency = STROKE_TRANS_ACTIVE,
		}):Play()
		TweenService:Create(data.text, TWEEN_PRESS, {
			TextColor3 = TEXT_ACTIVE,
			TextTransparency = 0,
		}):Play()
		dispararRipple(data.frame)
	else
		local props = {
			BackgroundColor3 = COLOR_IDLE,
			BackgroundTransparency = BG_TRANS_IDLE,
		}
		if data.def then
			props.Position = UDim2.new(0, data.def.x, 0, data.def.y)
		end
		TweenService:Create(data.frame, TWEEN_RELEASE, props):Play()
		TweenService:Create(data.stroke, TWEEN_RELEASE, {
			Color = STROKE_IDLE,
			Transparency = STROKE_TRANS_IDLE,
		}):Play()
		TweenService:Create(data.text, TWEEN_RELEASE, {
			TextColor3 = TEXT_IDLE,
			TextTransparency = 0.08,
		}):Play()
	end
end

local function setMouseState(inputType, pressed)
	local data = mouseFrames[inputType]
	if not data then return end

	local baseX = (inputType == Enum.UserInputType.MouseButton1) and 0 or 0.5
	local offsetX = (inputType == Enum.UserInputType.MouseButton1) and 0 or 2

	if pressed then
		TweenService:Create(data.frame, TWEEN_PRESS, {
			BackgroundColor3 = COLOR_ACTIVE,
			BackgroundTransparency = BG_TRANS_ACTIVE,
			Position = UDim2.new(baseX, offsetX, 0, 2),
		}):Play()
		TweenService:Create(data.stroke, TWEEN_PRESS, {
			Color = STROKE_ACTIVE,
			Transparency = STROKE_TRANS_ACTIVE,
		}):Play()
		TweenService:Create(data.text, TWEEN_PRESS, {
			TextColor3 = TEXT_ACTIVE,
			TextTransparency = 0,
		}):Play()
		dispararRipple(data.frame)
	else
		TweenService:Create(data.frame, TWEEN_RELEASE, {
			BackgroundColor3 = COLOR_IDLE,
			BackgroundTransparency = BG_TRANS_IDLE,
			Position = UDim2.new(baseX, offsetX, 0, 0),
		}):Play()
		TweenService:Create(data.stroke, TWEEN_RELEASE, {
			Color = STROKE_IDLE,
			Transparency = STROKE_TRANS_IDLE,
		}):Play()
		TweenService:Create(data.text, TWEEN_RELEASE, {
			TextColor3 = TEXT_IDLE,
			TextTransparency = 0.08,
		}):Play()
	end
end

UserInputService.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Keyboard then
		setKeyState(input.KeyCode, true)
	elseif mouseFrames[input.UserInputType] then
		setMouseState(input.UserInputType, true)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Keyboard then
		setKeyState(input.KeyCode, false)
	elseif mouseFrames[input.UserInputType] then
		setMouseState(input.UserInputType, false)
	end
end)
