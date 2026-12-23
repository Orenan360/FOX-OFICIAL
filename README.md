local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local TeleportService = game:GetService("TeleportService")
local Lighting = game:GetService("Lighting")

local LocalPlayer = Players.LocalPlayer
local Camera = Workspace.CurrentCamera

if game.PlaceId ~= 4924922222 then
	return
end

-- Cole aqui o Asset ID da logo FOX HUB (ex.: "rbxassetid://1234567890")
local FOX_BUTTON_IMAGE = "rbxassetid://0"

-- Opcional: coloque UserIds de devs para verificar presença no servidor
local DEV_USER_IDS = {}

local function detectarExecutor()
	local candidatos = {
		getgenv and getgenv().identifyexecutor,
		identifyexecutor,
		getgenv and getgenv().getexecutorname,
		getexecutorname,
	}

	for _, fn in ipairs(candidatos) do
		if type(fn) == "function" then
			local ok, nome, versao = pcall(fn)
			if ok and type(nome) == "string" and nome ~= "" then
				if type(versao) == "string" and versao ~= "" then
					return nome .. " (" .. versao .. ")"
				end
				return nome
			end
		end
	end

	return "Desconhecido"
end

local EXECUTOR_NOME = detectarExecutor()

local function safeLoad(url)
	local ok, res = pcall(function()
		local src = game:HttpGet(url)
		local fn = loadstring(src)
		return fn and fn() or nil
	end)
	return ok and res or nil
end

local function getRE(name)
	local re = ReplicatedStorage:FindFirstChild("RE")
	return re and re:FindFirstChild(name)
end

local function setRPText(mode, text)
	local re = getRE("1RPNam1eTex1t")
	if re and text ~= nil then
		pcall(function()
			re:FireServer(mode, text)
		end)
	end
end

local function setRPColor(mode, color)
	local re = getRE("1RPNam1eColo1r")
	if re and color then
		pcall(function()
			re:FireServer(mode, color)
		end)
	end
end

-- RP inicial seguro: nome FOX HUB em branco e bio vazia
task.spawn(function()
	task.wait(2)
	setRPText("RolePlayName", "FOX HUB")
	setRPColor("PickingRPNameColor", Color3.fromRGB(255, 255, 255))
	setRPText("RolePlayBio", "")
	setRPColor("PickingRPBioColor", Color3.fromRGB(255, 255, 255))
end)

local function collectScreenGuis(excludeGui)
	local found = {}
	local roots = {CoreGui, LocalPlayer:FindFirstChild("PlayerGui")}
	for _, root in ipairs(roots) do
		if root then
			for _, gui in ipairs(root:GetChildren()) do
				if gui:IsA("ScreenGui") and gui ~= excludeGui then
					found[gui] = true
				end
			end
		end
	end
	return found
end

-- Remove botão antigo se executar o script mais de uma vez
pcall(function()
	for _, root in ipairs({CoreGui, LocalPlayer:FindFirstChild("PlayerGui")}) do
		if root and root:FindFirstChild("FoxHubToggleGui") then
			root.FoxHubToggleGui:Destroy()
		end
	end
end)

local FoxGui = Instance.new("ScreenGui")
FoxGui.Name = "FoxHubToggleGui"
FoxGui.ResetOnSpawn = false
FoxGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
FoxGui.DisplayOrder = 999999

local okCore = pcall(function()
	FoxGui.Parent = CoreGui
end)
if not okCore then
	FoxGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local beforeGuis = collectScreenGuis(FoxGui)

-- Fallback simples caso SanderXYUI.lua não carregue no executor
local function criarFallbackWindow(titulo)
	local gui = Instance.new("ScreenGui")
	gui.Name = "FoxHubFallbackGui"
	gui.ResetOnSpawn = false
	gui.DisplayOrder = 999995
	local okP = pcall(function() gui.Parent = CoreGui end)
	if not okP then gui.Parent = LocalPlayer:WaitForChild("PlayerGui") end

	local main = Instance.new("Frame")
	main.Name = "Main"
	main.Size = UDim2.fromOffset(420, 290)
	main.Position = UDim2.new(0.5, -210, 0.5, -145)
	main.BackgroundColor3 = Color3.fromRGB(10, 8, 16)
	main.Active = true
	main.Draggable = true
	main.Parent = gui
	Instance.new("UICorner", main).CornerRadius = UDim.new(0, 10)

	local stroke = Instance.new("UIStroke", main)
	stroke.Color = Color3.fromRGB(168, 85, 247)
	stroke.Thickness = 1.5

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -16, 0, 32)
	title.Position = UDim2.fromOffset(8, 4)
	title.BackgroundTransparency = 1
	title.Text = titulo
	title.TextColor3 = Color3.fromRGB(255, 255, 255)
	title.Font = Enum.Font.GothamBold
	title.TextSize = 14
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = main

	local tabBar = Instance.new("ScrollingFrame")
	tabBar.Size = UDim2.new(0, 120, 1, -44)
	tabBar.Position = UDim2.fromOffset(8, 38)
	tabBar.BackgroundColor3 = Color3.fromRGB(16, 12, 26)
	tabBar.ScrollBarThickness = 3
	tabBar.Parent = main
	Instance.new("UICorner", tabBar).CornerRadius = UDim.new(0, 6)

	local tabLayout = Instance.new("UIListLayout", tabBar)
	tabLayout.Padding = UDim.new(0, 4)

	local contentArea = Instance.new("Frame")
	contentArea.Size = UDim2.new(1, -140, 1, -44)
	contentArea.Position = UDim2.fromOffset(134, 38)
	contentArea.BackgroundTransparency = 1
	contentArea.Parent = main

	local pages = {}
	local function makeTab(opts)
		local page = Instance.new("ScrollingFrame")
		page.Size = UDim2.fromScale(1, 1)
		page.BackgroundColor3 = Color3.fromRGB(14, 12, 20)
		page.ScrollBarThickness = 4
		page.Visible = (#pages == 0)
		page.Parent = contentArea
		Instance.new("UICorner", page).CornerRadius = UDim.new(0, 6)

		local list = Instance.new("UIListLayout", page)
		list.Padding = UDim.new(0, 6)

		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(1, -8, 0, 28)
		btn.BackgroundColor3 = Color3.fromRGB(115, 42, 205)
		btn.Text = opts.Name
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Font = Enum.Font.GothamSemibold
		btn.TextSize = 12
		btn.Parent = tabBar
		Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

		btn.MouseButton1Click:Connect(function()
			for _, p in ipairs(pages) do p.Visible = false end
			page.Visible = true
		end)
		table.insert(pages, page)

		local tabObj = {}
		function tabObj:AddLabel(txt)
			local l = Instance.new("TextLabel")
			l.Size = UDim2.new(1, -8, 0, 22)
			l.BackgroundTransparency = 1
			l.Text = txt
			l.TextColor3 = Color3.fromRGB(255, 80, 80)
			l.Font = Enum.Font.GothamBold
			l.TextSize = 12
			l.TextXAlignment = Enum.TextXAlignment.Left
			l.Parent = page
			return l
		end
		function tabObj:AddParagraph(t, v)
			local l = Instance.new("TextLabel")
			l.Size = UDim2.new(1, -8, 0, 34)
			l.BackgroundColor3 = Color3.fromRGB(24, 20, 34)
			l.Text = t .. (v ~= "" and (": " .. v) or "")
			l.TextColor3 = Color3.fromRGB(240, 235, 255)
			l.Font = Enum.Font.Gotham
			l.TextSize = 12
			l.TextWrapped = true
			l.Parent = page
			Instance.new("UICorner", l).CornerRadius = UDim.new(0, 5)
			return { Set = function(_, nv, nt) l.Text = (nt or t) .. ": " .. tostring(nv or "") end }
		end
		function tabObj:AddButton(o)
			local b = Instance.new("TextButton")
			b.Size = UDim2.new(1, -8, 0, 30)
			b.BackgroundColor3 = Color3.fromRGB(115, 42, 205)
			b.Text = o.Name
			b.TextColor3 = Color3.fromRGB(255, 255, 255)
			b.Font = Enum.Font.GothamSemibold
			b.TextSize = 12
			b.Parent = page
			Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
			b.MouseButton1Click:Connect(function() if o.Callback then pcall(o.Callback) end end)
		end
		function tabObj:AddToggle(o)
			local state = o.Default or false
			local b = Instance.new("TextButton")
			b.Size = UDim2.new(1, -8, 0, 30)
			b.BackgroundColor3 = state and Color3.fromRGB(168, 85, 247) or Color3.fromRGB(32, 28, 44)
			b.Text = (state and "[ON] " or "[OFF] ") .. o.Name
			b.TextColor3 = Color3.fromRGB(255, 255, 255)
			b.Font = Enum.Font.GothamSemibold
			b.TextSize = 11
			b.TextWrapped = true
			b.Parent = page
			Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
			b.MouseButton1Click:Connect(function()
				state = not state
				b.BackgroundColor3 = state and Color3.fromRGB(168, 85, 247) or Color3.fromRGB(32, 28, 44)
				b.Text = (state and "[ON] " or "[OFF] ") .. o.Name
				if o.Callback then pcall(o.Callback, state) end
			end)
		end
		function tabObj:AddTextbox(o)
			local tb = Instance.new("TextBox")
			tb.Size = UDim2.new(1, -8, 0, 30)
			tb.BackgroundColor3 = Color3.fromRGB(26, 22, 38)
			tb.PlaceholderText = o.Name
			tb.Text = o.Default or ""
			tb.TextColor3 = Color3.fromRGB(255, 255, 255)
			tb.Font = Enum.Font.Gotham
			tb.TextSize = 12
			tb.Parent = page
			Instance.new("UICorner", tb).CornerRadius = UDim.new(0, 6)
			tb.FocusLost:Connect(function()
				local val = tb.Text
				if o.TextDisappear then tb.Text = "" end
				if o.Callback then pcall(o.Callback, val) end
			end)
		end
		return tabObj
	end

	return { MainFrame = main, MakeTab = function(_, o) return makeTab(o) end }
end

local sanderXYUI = safeLoad("https://raw.githubusercontent.com/kigredns/testUIDK/refs/heads/main/SanderXYUI.lua")
local window
if sanderXYUI and sanderXYUI.MakeWindow then
	local okW, resW = pcall(function()
		return sanderXYUI:MakeWindow({
			Name = "FOX HUB | BROOKHAVEN RP 🏡",
			HidePremium = false,
			SaveConfig = true,
			IntroEnabled = false,
			ConfigFolder = "FoxHubCfg",
		})
	end)
	window = (okW and resW) or criarFallbackWindow("FOX HUB | BROOKHAVEN RP 🏡")
else
	warn("SanderXYUI.lua indisponível; usando UI fallback do FOX HUB.")
	window = criarFallbackWindow("FOX HUB | BROOKHAVEN RP 🏡")
end

local hubGuis = {}
local hookedGuis = {}

local function atualizarListaHubGuis()
	table.clear(hubGuis)
	local afterGuis = collectScreenGuis(FoxGui)

	for gui in pairs(afterGuis) do
		if not beforeGuis[gui] then
			table.insert(hubGuis, gui)
		end
	end

	if #hubGuis == 0 then
		for gui in pairs(afterGuis) do
			local n = string.lower(gui.Name)
			if n:find("sander") or n:find("orion") or n:find("fox") or n:find("brookhaven") or gui:FindFirstChild("Main") then
				table.insert(hubGuis, gui)
			end
		end
	end
end

-- Botão flutuante FOX Hub com suporte a imagem (fallback em texto se ID não estiver setado)
local FoxButton = Instance.new("ImageButton")
FoxButton.Name = "FoxHubButton"
FoxButton.Size = UDim2.new(0, 64, 0, 64)
FoxButton.Position = UDim2.new(0, 18, 0.5, -32)
FoxButton.BackgroundColor3 = Color3.fromRGB(10, 8, 16)
FoxButton.BorderSizePixel = 0
FoxButton.Image = ""
FoxButton.AutoButtonColor = false
FoxButton.Active = true
FoxButton.Parent = FoxGui

Instance.new("UICorner", FoxButton).CornerRadius = UDim.new(0.28, 0)

local FoxImage = Instance.new("ImageLabel")
FoxImage.Name = "LogoImage"
FoxImage.Size = UDim2.fromScale(1, 1)
FoxImage.BackgroundTransparency = 1
FoxImage.Image = FOX_BUTTON_IMAGE
FoxImage.ScaleType = Enum.ScaleType.Crop
FoxImage.Parent = FoxButton

Instance.new("UICorner", FoxImage).CornerRadius = UDim.new(0.28, 0)

local FoxFallbackText = Instance.new("TextLabel")
FoxFallbackText.Name = "FallbackText"
FoxFallbackText.Size = UDim2.fromScale(1, 1)
FoxFallbackText.BackgroundTransparency = 1
FoxFallbackText.RichText = true
FoxFallbackText.Text = '<font color="#FFFFFF">FOX</font>\n<font color="#FF2A2A">Hub</font>'
FoxFallbackText.TextColor3 = Color3.fromRGB(255, 255, 255)
FoxFallbackText.Font = Enum.Font.GothamBlack
FoxFallbackText.TextSize = 13
FoxFallbackText.Parent = FoxButton

local temImagemValida = FOX_BUTTON_IMAGE ~= "" and FOX_BUTTON_IMAGE ~= "rbxassetid://0"
FoxImage.Visible = temImagemValida
FoxFallbackText.Visible = not temImagemValida

local dragging = false
local moved = false
local dragInput = nil
local dragStart = Vector2.zero
local startPos = UDim2.zero

FoxButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		moved = false
		dragStart = input.Position
		startPos = FoxButton.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

FoxButton.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and input == dragInput then
		local delta = input.Position - dragStart
		if delta.Magnitude > 8 then
			moved = true
		end
		FoxButton.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

local ROXO = Color3.fromRGB(168, 85, 247)
local ROXO_ESCURO = Color3.fromRGB(115, 42, 205)
local PRETO_UI = Color3.fromRGB(8, 8, 12)

local function ehCiano(c)
	return c.B > 0.45 and c.G > 0.25 and c.R < 0.55
end

local function contemLabelSemBorda(container)
	if not container then return false end
	for _, d in ipairs(container:GetDescendants()) do
		if d:IsA("TextLabel") then
			local t = tostring(d.Text or "")
			if t == "Atualizações" or t:find("^Atualizações")
				or t == "Mapa status" or t:find("^Mapa status")
				or t == "Super Poderes" or t:find("^Super Poderes")
				or t == "Status Atualização" or t:find("^Status Atualização")
				or t == "Sistema RGB" or t:find("^Sistema RGB")
				or t == "Proteções Local & Anti Lags" or t:find("^Proteções Local")
				or t == "Efeito e desefeitos" or t:find("^Efeito e desefeitos")
				or t == "MENU Esp" or t:find("^MENU Esp")
				or t == "Spam Vários Jatos <BETA>" or t:find("^Spam Vários Jatos")
				or t == "Auto Spamar Jatos <Jogador>" or t:find("^Auto Spamar Jatos") then
				return true
			end
		end
	end
	return false
end

local function garantirBordaTexto(label, corBorda)
	local stroke = label:FindFirstChildOfClass("UIStroke")
	if not stroke then
		stroke = Instance.new("UIStroke")
		stroke.Parent = label
	end
	stroke.Enabled = true
	stroke.Color = corBorda or ROXO
	stroke.Thickness = 1.2
end

local function removerClipDeAba(obj)
	if not (obj:IsA("ImageLabel") or obj:IsA("ImageButton")) then return end
	if obj:IsDescendantOf(FoxButton) then return end
	if obj.Image == "rbxassetid://7734021680" or obj.Image == "" then
		obj.Visible = false
		obj.Image = ""
		return
	end
	local parent = obj.Parent
	if parent and parent:IsA("GuiObject") then
		local temTextoIrmao = false
		for _, sib in ipairs(parent:GetChildren()) do
			if sib:IsA("TextLabel") and sib.Text ~= "" then
				temTextoIrmao = true
				break
			end
		end
		if temTextoIrmao and parent.AbsoluteSize.X > 70 and parent.AbsoluteSize.Y <= 65 then
			obj.Visible = false
			obj.Image = ""
		end
	end
end

local function estilizarObjeto(obj)
	if not obj or not obj.Parent then return end
	if obj == FoxButton or obj:IsDescendantOf(FoxButton) then return end

	if obj:IsA("UIStroke") then
		local parent = obj.Parent
		if parent and contemLabelSemBorda(parent) then
			obj.Enabled = false
			obj.Thickness = 0
		elseif not (parent and parent:IsA("TextLabel")) then
			obj.Color = ROXO
		end
	elseif obj:IsA("Frame") or obj:IsA("ScrollingFrame") or obj:IsA("TextButton") then
		local bg = obj.BackgroundColor3
		if ehCiano(bg) then
			obj.BackgroundColor3 = ROXO_ESCURO
		elseif obj.BackgroundTransparency < 0.9 and bg.R < 0.28 and bg.G < 0.28 and bg.B < 0.35 then
			obj.BackgroundColor3 = PRETO_UI
		end
		if obj:IsA("Frame") and (obj.Size.Y.Offset <= 2 or obj.Size.X.Offset <= 2) and bg.G > 0.35 and bg.B > 0.45 then
			obj.BackgroundColor3 = ROXO
		end
	elseif obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
		removerClipDeAba(obj)
		if ehCiano(obj.ImageColor3) then
			obj.ImageColor3 = ROXO
		end
	elseif obj:IsA("TextLabel") then
		local txt = obj.Text or ""
		if txt:find("Sander XY") or txt:find("BrookHaven") or txt:find("Summer") or txt:find("Member") then
			obj.RichText = true
			obj.Text = "FOX HUB | BROOKHAVEN RP 🏡"
			obj.TextColor3 = Color3.fromRGB(255, 255, 255)
		elseif txt:find("By SanderDev") then
			obj.Text = "FOX HUB"
			obj.TextColor3 = ROXO
		elseif txt:find("Welcome!") then
			obj.Text = "Bem-vindo"
			obj.TextColor3 = Color3.fromRGB(255, 255, 255)
		elseif txt == "Atualizações" or txt:find("^Atualizações")
			or txt == "Mapa status" or txt:find("^Mapa status")
			or txt == "Super Poderes" or txt:find("^Super Poderes")
			or txt == "Status Atualização" or txt:find("^Status Atualização")
			or txt == "Sistema RGB" or txt:find("^Sistema RGB")
			or txt == "Proteções Local & Anti Lags" or txt:find("^Proteções Local")
			or txt == "Efeito e desefeitos" or txt:find("^Efeito e desefeitos")
			or txt == "MENU Esp" or txt:find("^MENU Esp")
			or txt == "Spam Vários Jatos <BETA>" or txt:find("^Spam Vários Jatos")
			or txt == "Auto Spamar Jatos <Jogador>" or txt:find("^Auto Spamar Jatos") then
			obj.TextColor3 = Color3.fromRGB(255, 50, 50)
			obj.TextSize = 12
			local s = obj:FindFirstChildOfClass("UIStroke")
			if s then s.Enabled = false end
		elseif txt == "Novidades do Hub" or txt:find("Novidades do Hub") then
			obj.TextColor3 = Color3.fromRGB(240, 235, 255)
			obj.TextSize = 16
		elseif txt:find("^Nome do Jogo:") or txt:find("^Executor:") then
			obj.TextColor3 = Color3.fromRGB(255, 255, 255)
			obj.TextSize = 17
			garantirBordaTexto(obj, ROXO)
		elseif ehCiano(obj.TextColor3) then
			obj.TextColor3 = ROXO
		end
	end
end

local function aplicarVisualCabecalho()
	if #hubGuis == 0 then
		atualizarListaHubGuis()
	end

	for _, hubGui in ipairs(hubGuis) do
		if hubGui and hubGui.Parent then
			hubGui.Enabled = true
			if not hookedGuis[hubGui] then
				hookedGuis[hubGui] = true
				hubGui.DescendantAdded:Connect(function(desc)
					task.defer(function()
						estilizarObjeto(desc)
					end)
				end)
			end
			for _, obj in ipairs(hubGui:GetDescendants()) do
				estilizarObjeto(obj)
			end
		end
	end
end

local menuVisivel = true

local function setHubVisible(state)
	menuVisivel = state

	if #hubGuis == 0 then
		atualizarListaHubGuis()
	end

	local aplicouEmGui = false
	for _, hubGui in ipairs(hubGuis) do
		if hubGui and hubGui.Parent then
			hubGui.Enabled = state
			aplicouEmGui = true
		end
	end

	if not aplicouEmGui then
		pcall(function()
			if typeof(window) == "table" and window.MainFrame then
				window.MainFrame.Visible = state
			elseif typeof(window) == "table" and window.Toggle then
				window:Toggle()
			end
		end)
	end
end

FoxButton.Activated:Connect(function()
	if moved then return end
	setHubVisible(not menuVisivel)
end)

-- Aba Informações
local infoTab = window:MakeTab({
	Name = "Informações",
	PremiumOnly = false,
})

infoTab:AddButton({
	Name = "Discord (Em desenvolvimento)",
	Callback = function()
		warn("Discord ainda está em desenvolvimento.")
	end,
})

infoTab:AddLabel("Atualizações")
infoTab:AddParagraph("Novidades do Hub", "")

infoTab:AddLabel("Mapa status")
infoTab:AddParagraph("Nome do Jogo: BROOKHAVEN 🎁RP", "")
infoTab:AddParagraph("Executor: " .. EXECUTOR_NOME, "")

-- Aba Inicio (Super Poderes + Status Atualização + Sistema RGB)
local inicioTab = window:MakeTab({
	Name = "Inicio",
	PremiumOnly = false,
})

inicioTab:AddLabel("Super Poderes")

local customSpeed = 16
local customJump = 50
local customGravity = 196.2

local function aplicarPoderes(char)
	local hum = char and char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.UseJumpPower = true
		hum.WalkSpeed = customSpeed
		hum.JumpPower = customJump
	end
	Workspace.Gravity = customGravity
end

inicioTab:AddTextbox({
	Name = "Velocidade (Definir A Velocidade)",
	Default = "",
	TextDisappear = true,
	Callback = function(v)
		local n = tonumber(v)
		if n and n > 0 then
			customSpeed = n
			aplicarPoderes(LocalPlayer.Character)
		end
	end,
})

inicioTab:AddTextbox({
	Name = "Pulos (Definir Os Pulos)",
	Default = "",
	TextDisappear = true,
	Callback = function(v)
		local n = tonumber(v)
		if n and n >= 0 then
			customJump = n
			aplicarPoderes(LocalPlayer.Character)
		end
	end,
})

inicioTab:AddTextbox({
	Name = "Gravidade (Definir A Gravidade)",
	Default = "",
	TextDisappear = true,
	Callback = function(v)
		local n = tonumber(v)
		if n and n >= 0 then
			customGravity = n
			aplicarPoderes(LocalPlayer.Character)
		end
	end,
})

inicioTab:AddButton({
	Name = "Reseta <Velocidade/Gravidade/Pulos>",
	Callback = function()
		custom
