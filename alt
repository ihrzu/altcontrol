--[[ 
    OMEGA COMPACT v2.0 | Admin: emdwarrior
    Toggle UI: [Left Shift]
--]]

local Admin = "emdwarrior"
local Prefix = "!"
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Noclip, Active, Mimic, CurAnim = false, false, nil, nil

-- Loading Sequence
local function Load()
    local str = "Loading Omega Master..."
    for i = 1, #str do print(str:sub(1,i)) task.wait(0.05) end
    print("Omega Script Loaded. Admin: " .. Admin)
end
task.spawn(Load)

-- UI Setup
local SG = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
local Frame = Instance.new("Frame", SG)
Frame.Size = UDim2.new(0, 200, 0, 250)
Frame.Position = UDim2.new(0.8, 0, 0.4, 0)
Frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Frame.BorderSizePixel = 0
Frame.Visible = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "OMEGA COMMANDS [L-SHIFT]"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Title.TextSize = 14

local List = Instance.new("TextLabel", Frame)
List.Size = UDim2.new(1, 0, 1, -30)
List.Position = UDim2.new(0, 0, 0, 30)
List.Text = "!bring\n!follow\n!orbit\n!vortex\n!wall\n!fly\n!mimic\n!salute\n!aura\n!click\n!fling\n!lagfix\n!stop\n!quit"
List.TextColor3 = Color3.new(0.8, 0.8, 0.8)
List.BackgroundTransparency = 1
List.TextYAlignment = Enum.TextYAlignment.Top

-- UI Toggle
game:GetService("UserInputService").InputBegan:Connect(function(input, gpe)
    if not gpe and input.KeyCode == Enum.KeyCode.LeftShift then
        Frame.Visible = not Frame.Visible
    end
end)

-- Noclip Logic
RunService.Stepped:Connect(function()
    if Noclip and LocalPlayer.Character then
        for _, v in pairs(LocalPlayer.Character:GetDescendants()) do
            if v:IsA("BasePart") then v.CanCollide = false end
        end
    end
end)

local function GetIdx()
    local a = {}
    for _, p in pairs(Players:GetPlayers()) do if p.Name ~= Admin then table.insert(a, p.Name) end end
    table.sort(a)
    for i, n in ipairs(a) do if n == LocalPlayer.Name then return i, #a end end
    return 1, 1
end

-- Commands
local Cmds = {}
Cmds.stop = function() Active, Noclip = false, false; if Mimic then Mimic:Disconnect() end; if CurAnim then CurAnim:Stop() end; RunService:Set3dRenderingEnabled(true); local hrp = LocalPlayer.Character.HumanoidRootPart; if hrp:FindFirstChild("VoltSpin") then hrp.VoltSpin:Destroy() end; if hrp:FindFirstChild("BodyVelocity") then hrp.BodyVelocity:Destroy() end; for _, v in pairs(LocalPlayer.Character:GetChildren()) do if v:IsA("Trail") then v:Destroy() end end end
Cmds.bring = function() Cmds.stop(); local ad = Players:FindFirstChild(Admin); if ad then local i, t = GetIdx(); LocalPlayer.Character:SetPrimaryPartCFrame(ad.Character.HumanoidRootPart.CFrame * CFrame.new((i-(t/2)-0.5)*4, 0, -5)) end end
Cmds.orbit = function() Active, Noclip = true, true; task.spawn(function() while Active do local ad = Players:FindFirstChild(Admin); if ad then local i, t = GetIdx(); local ang = (i/t)*(math.pi*2)+(tick()*3); LocalPlayer.Character.HumanoidRootPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame:Lerp(ad.Character.HumanoidRootPart.CFrame * CFrame.new(math.cos(ang)*10, 0, math.sin(ang)*10), 0.1) end RunService.RenderStepped:Wait() end end) end
Cmds.vortex = function() Active, Noclip = true, true; task.spawn(function() while Active do local ad = Players:FindFirstChild(Admin); if ad then local i, t = GetIdx(); local p = math.sin(tick()*2)*6+12; local ang = (i/t)*(math.pi*2)+(tick()*4); local tp = ad.Character.HumanoidRootPart.Position + Vector3.new(math.cos(ang)*p, 5, math.sin(ang)*p); LocalPlayer.Character.HumanoidRootPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame:Lerp(CFrame.new(tp, ad.Character.HumanoidRootPart.Position), 0.1) end task.wait() end end) end
Cmds.wall = function() Active, Noclip = true, true; task.spawn(function() while Active do local ad = Players:FindFirstChild(Admin); if ad then local i, t = GetIdx(); LocalPlayer.Character.HumanoidRootPart.CFrame = ad.Character.HumanoidRootPart.CFrame * CFrame.new((i-(t/2)-0.5)*3.5, 0, -6) end task.wait() end end) end
Cmds.fly = function() Active, Noclip = true, true; local bv = Instance.new("BodyVelocity", LocalPlayer.Character.HumanoidRootPart); bv.MaxForce = Vector3.new(1e6,1e6,1e6); task.spawn(function() while Active do local ad = Players:FindFirstChild(Admin); if ad then bv.Velocity = (ad.Character.HumanoidRootPart.Position + Vector3.new(0, 15, 0) - LocalPlayer.Character.HumanoidRootPart.Position) * 5 end task.wait() end bv:Destroy() end) end
Cmds.mimic = function() local ad = Players:FindFirstChild(Admin); if ad then Mimic = ad.Character.Humanoid.Jumping:Connect(function() LocalPlayer.Character.Humanoid.Jump = true end) end end
Cmds.aura = function() local t = Instance.new("Trail", LocalPlayer.Character); local a0, a1 = Instance.new("Attachment", LocalPlayer.Character.Head), Instance.new("Attachment", LocalPlayer.Character.HumanoidRootPart); t.Attachment0, t.Attachment1, t.Lifetime = a0, a1, 0.6; t.Color = ColorSequence.new(Color3.fromHSV(tick()%1,1,1)) end
Cmds.salute = function() local an = Instance.new("Animation"); an.AnimationId = "rbxassetid://3333499508"; CurAnim = LocalPlayer.Character.Humanoid:LoadAnimation(an); CurAnim:Play() end
Cmds.fling = function() local s = Instance.new("BodyAngularVelocity", LocalPlayer.Character.HumanoidRootPart); s.Name = "VoltSpin"; s.MaxTorque = Vector3.new(0, 1e6, 0); s.AngularVelocity = Vector3.new(0, 9e4, 0) end
Cmds.lagfix = function() RunService:Set3dRenderingEnabled(false) end
Cmds.say = function(args) table.remove(args,1); local m = table.concat(args," "); if game:GetService("TextChatService").ChatVersion == Enum.ChatVersion.TextChatService then game:GetService("TextChatService").TextChannels.RBXGeneral:SendAsync(m) else game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(m, "All") end end
Cmds.quit = function() if LocalPlayer.Name ~= Admin then game:Shutdown() end end

-- Listener
local function onChat(p, m)
    if p.Name == Admin or p.DisplayName == Admin then
        if m:sub(1, #Prefix) == Prefix then
            local args = m:sub(#Prefix + 1):split(" ")
            local c = args[1]:lower()
            if LocalPlayer.Name ~= Admin and Cmds[c] then Cmds[c](args) end
        end
    end
end
for _, p in pairs(Players:GetPlayers()) do p.Chatted:Connect(function(m) onChat(p, m) end) end
Players.PlayerAdded:Connect(function(p) p.Chatted:Connect(function(m) onChat(p, m) end) end)
