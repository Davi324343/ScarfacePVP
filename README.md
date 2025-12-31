
-- [[ PVP SCARFACE ULTRA - CLICK FOV EDITION ]] --

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- CONFIGURAÇÕES GLOBAIS
_G.AimbotEnabled = false
_G.ESPEnabled = false
_G.TracersEnabled = false
_G.InfJump = false
_G.NoClip = false
_G.RGBEnabled = true
_G.FovRadius = 50 -- Começa em 50
_G.WalkSpeed = 16
_G.JumpPower = 50
local AccentColor = Color3.fromRGB(0, 170, 255)

-- LÓGICA RGB
task.spawn(function()
    while true do
        for i = 0, 1, 0.005 do
            if _G.RGBEnabled then
                AccentColor = Color3.fromHSV(i, 0.8, 1)
            else
                AccentColor = Color3.fromRGB(0, 170, 255)
            end
            task.wait()
        end
    end
end)

-- CIRCULO DO FOV (DESENHO DIRETO)
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 60
FOVCircle.Filled = false
FOVCircle.Transparency = 1
FOVCircle.Visible = false 

-- GERENCIADOR DE VISUAIS PERSISTENTES
local function ManageVisuals(player)
    local line = Drawing.new("Line")
    line.Thickness = 1.5
    line.Transparency = 1

    RunService.RenderStepped:Connect(function()
        if player.Parent and player ~= LocalPlayer then
            local char = player.Character
            if char and char:FindFirstChild("HumanoidRootPart") and char:FindFirstChild("Humanoid") then
                local pos, onScreen = Camera:WorldToViewportPoint(char.HumanoidRootPart.Position)
                
                if _G.TracersEnabled and onScreen and char.Humanoid.Health > 0 then
                    line.Color = AccentColor
                    line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
                    line.To = Vector2.new(pos.X, pos.Y)
                    line.Visible = true
                else
                    line.Visible = false
                end

                if _G.ESPEnabled and char.Humanoid.Health > 0 then
                    local high = char:FindFirstChild("Scarface_ESP")
                    if not high then
                        high = Instance.new("Highlight", char)
                        high.Name = "Scarface_ESP"
                    end
                    high.FillColor = AccentColor
                    high.OutlineColor = Color3.new(1, 1, 1)
                elseif char:FindFirstChild("Scarface_ESP") then
                    char.Scarface_ESP:Destroy()
                end
            else
                line.Visible = false
            end
        else
            line.Visible = false
        end
    end)
end

for _, p in pairs(Players:GetPlayers()) do ManageVisuals(p) end
Players.PlayerAdded:Connect(ManageVisuals)

-- INTERFACE
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "Scarface_ClickFOV"
ScreenGui.ResetOnSpawn = false

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 320, 0, 420)
Main.Position = UDim2.new(0.5, -160, 0.5, -210)
Main.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
Main.Visible = false
Main.Draggable = true
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 15)
local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Thickness = 2

local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, 0, 0, 45)
Title.Text = "PvP SCARFACE ULTRA"
Title.Font = Enum.Font.GothamBold
Title.TextColor3 = Color3.new(1,1,1)
Title.TextSize = 16
Title.BackgroundTransparency = 1

local Container = Instance.new("Frame", Main)
Container.Size = UDim2.new(1, -20, 1, -110)
Container.Position = UDim2.new(0, 10, 0, 95)
Container.BackgroundTransparency = 1

local TabFrame = Instance.new("Frame", Main)
TabFrame.Size = UDim2.new(1, -20, 0, 35)
TabFrame.Position = UDim2.new(0, 10, 0, 50)
TabFrame.BackgroundTransparency = 1
Instance.new("UIListLayout", TabFrame).FillDirection = Enum.FillDirection.Horizontal

local function CreatePage(name)
    local p = Instance.new("ScrollingFrame", Container)
    p.Size = UDim2.new(1, 0, 1, 0)
    p.BackgroundTransparency = 1
    p.Visible = false
    p.ScrollBarThickness = 0
    Instance.new("UIListLayout", p).Padding = UDim.new(0, 10)
    local b = Instance.new("TextButton", TabFrame)
    b.Size = UDim2.new(0.33, 0, 1, 0)
    b.Text = name
    b.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    Instance.new("UICorner", b)
    b.MouseButton1Click:Connect(function()
        for _, page in pairs(Container:GetChildren()) do page.Visible = false end
        p.Visible = true
    end)
    return p
end

local PagePvP = CreatePage("PvP")
local PagePlayer = CreatePage("Player")
local PageVisuals = CreatePage("Visuals")
PagePvP.Visible = true

local function AddToggle(parent, text, callback)
    local b = Instance.new("TextButton", parent)
    b.Size = UDim2.new(1, 0, 0, 40)
    b.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
    b.Text = text .. " ( OFF )"
    b.TextColor3 = Color3.fromRGB(150, 150, 150)
    b.Font = Enum.Font.GothamMedium
    Instance.new("UICorner", b)
    local s = Instance.new("UIStroke", b)
    s.Color = Color3.fromRGB(40, 40, 40)
    local active = false
    b.MouseButton1Click:Connect(function()
        active = not active
        b.Text = active and text .. " ( ON )" or text .. " ( OFF )"
        b.TextColor3 = active and Color3.new(1, 1, 1) or Color3.fromRGB(150, 150, 150)
        callback(active)
    end)
    RunService.RenderStepped:Connect(function()
        if active then s.Color = AccentColor else s.Color = Color3.fromRGB(40, 40, 40) end
    end)
end

-- BOTÃO ESPECIAL DE CICLO DO FOV
local FOVButton = Instance.new("TextButton", PagePvP)
FOVButton.Size = UDim2.new(1, 0, 0, 40)
FOVButton.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
FOVButton.Text = "Tamanho FOV: " .. _G.FovRadius
FOVButton.TextColor3 = Color3.new(1, 1, 1)
FOVButton.Font = Enum.Font.GothamMedium
Instance.new("UICorner", FOVButton)
local FOVStroke = Instance.new("UIStroke", FOVButton)
FOVStroke.Thickness = 2

FOVButton.MouseButton1Click:Connect(function()
    if _G.FovRadius >= 300 then
        _G.FovRadius = 50
    else
        _G.FovRadius = _G.FovRadius + 50
    end
    FOVButton.Text = "Tamanho FOV: " .. _G.FovRadius
end)

AddToggle(PagePvP, "Aimbot", function(v) _G.AimbotEnabled = v end)
AddToggle(PagePvP, "Ver Circulo", function(v) FOVCircle.Visible = v end)

AddToggle(PagePlayer, "Pulo Infinito", function(v) _G.InfJump = v end)
AddToggle(PageVisuals, "ESP", function(v) _G.ESPEnabled = v end)
AddToggle(PageVisuals, "Tracers", function(v) _G.TracersEnabled = v end)

-- TOGGLE ICON
local Toggle = Instance.new("ImageButton", ScreenGui)
Toggle.Size = UDim2.new(0, 50, 0, 50)
Toggle.Position = UDim2.new(0, 20, 0.5, -25)
Toggle.Image = "rbxassetid://5252447904"
Toggle.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
Toggle.Draggable = true
Instance.new("UICorner", Toggle).CornerRadius = UDim.new(0, 10)
local ToggleStroke = Instance.new("UIStroke", Toggle)
ToggleStroke.Thickness = 2

-- LOOP DE ATUALIZAÇÃO
RunService.RenderStepped:Connect(function()
    MainStroke.Color = AccentColor
    ToggleStroke.Color = AccentColor
    Toggle.ImageColor3 = AccentColor
    FOVStroke.Color = AccentColor
    
    -- Círculo no centro
    FOVCircle.Radius = _G.FovRadius
    FOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    FOVCircle.Color = AccentColor

    if _G.AimbotEnabled then
        local Target = nil
        local MaxDist = _G.FovRadius
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild("Head") and v.Character.Humanoid.Health > 0 then
                local Pos, On = Camera:WorldToViewportPoint(v.Character.Head.Position)
                if On then
                    local Dist = (Vector2.new(Pos.X, Pos.Y) - Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)).Magnitude
                    if Dist < MaxDist then Target = v MaxDist = Dist end
                end
            end
        end
        if Target then Camera.CFrame = CFrame.new(Camera.CFrame.Position, Target.Character.Head.Position) end
    end
end)

Toggle.MouseButton1Click:Connect(function() Main.Visible = not Main.Visible end)
