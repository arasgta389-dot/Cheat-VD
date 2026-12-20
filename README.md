local P=game:GetService("Players")
local R=game:GetService("RunService")
local L=game:GetService("Lighting")
local W=game:GetService("Workspace")
local pl=P.LocalPlayer
local cam=W.CurrentCamera
local CoreGui=nil
pcall(function() CoreGui=game:GetService("CoreGui") end)

local function gp()
    if CoreGui then return CoreGui end
    return pl.PlayerGui
end

for _,n in ipairs({"VD_E","VD_G","VD_CR","VD_AB"}) do
    local o=W:FindFirstChild(n) or pl.PlayerGui:FindFirstChild(n)
    if o then o:Destroy() end
    if CoreGui and CoreGui:FindFirstChild(n) then CoreGui[n]:Destroy() end
end

local C={EP=true,EK=true,EG=true,SFX=true,FOV=90,ZM=35,SP=1,SK=1,
FB=false,NF=false,AMB=false,NS=false,NP=false,CR=false,LR=false,AB=true,
PC=Color3.fromRGB(0,255,0),KC=Color3.fromRGB(255,0,0),LC=Color3.fromRGB(255,255,255),GC=Color3.fromRGB(255,220,0)}

local _killerCache={}

local function isK(p)
    local c=p.Character
    if p.Team then
        local tn=p.Team.Name:lower()
        if tn=="killer" or tn=="murderer" or tn=="slasher" or tn=="killerteam" or tn=="murdererteam" then return true end
        if tn:find("survivor") or tn:find("innocent") or tn:find("civilian") then return false end
    end
    local attrs={"IsKiller","Killer","IsMurderer","Murderer","Role","Team"}
    for _,a in ipairs(attrs) do
        local v=p:GetAttribute(a)
        if v==true or (type(v)=="string" and (v:lower():find("kill") or v:lower():find("mur"))) then return true end
        if v==false or (type(v)=="string" and (v:lower():find("surv") or v:lower():find("inn"))) then return false end
        if c then
            local cv=c:GetAttribute(a)
            if cv==true or (type(cv)=="string" and (cv:lower():find("kill") or cv:lower():find("mur"))) then return true end
            if cv==false or (type(cv)=="string" and (cv:lower():find("surv") or cv:lower():find("inn"))) then return false end
        end
    end
    if c then
        for _,o in ipairs(c:GetDescendants()) do
            local n=o.Name:lower()
            if n=="killer" or n=="murderer" or n=="killerweapon" or n=="killerstatus" or n=="killeraura" then return true end
            if n=="survivor" or n=="innocent" or n=="survivorstatus" then return false end
        end
        for _,o in ipairs(c:GetDescendants()) do
            local n=o.Name:lower()
            if n=="killer_knife" or n=="killerknife" or n=="murderer_knife" or n=="slasher_knife" or n=="attackhitbox" then return true end
        end
        local h=c:FindFirstChildOfClass("Humanoid")
        if h and h.MaxHealth>200 then return true end
    end
    return false
end

local function resolveKillers()
    _killerCache={}
    local list={}
    for _,p in ipairs(P:GetPlayers()) do
        if p~=pl and isK(p) then table.insert(list,p) end
    end
    if #list>1 then
        local strict=nil
        for _,p in ipairs(list) do
            local tn=p.Team and p.Team.Name:lower() or ""
            if tn:find("killer") or tn:find("murder") or tn:find("slasher") then strict=p; break end
        end
        if strict then list={strict} else list={list[1]} end
    end
    for _,p in ipairs(list) do _killerCache[p]=true end
end

local function isKOne(p)
    if p==pl then return isK(pl) end
    if _killerCache[p] then return true end
    if next(_killerCache)==nil then return isK(p) end
    return false
end

local function getBots()
    local out={}
    for _,m in ipairs(W:GetChildren()) do
        if m:IsA("Model") and m~=pl.Character then
            local h=m:FindFirstChildOfClass("Humanoid")
            if h and not P:GetPlayerFromCharacter(m) then
                table.insert(out,m)
            end
        end
    end
    return out
end

local function isBotKiller(m)
    local n=m.Name:lower()
    if n:find("killer") or n:find("murder") or n:find("slasher") then return true end
    for _,o in ipairs(m:GetDescendants()) do
        local on=o.Name:lower()
        if on=="killer_knife" or on=="killerknife" or on=="murderer_knife" or on=="attackhitbox" then return true end
    end
    local h=m:FindFirstChildOfClass("Humanoid")
    if h and h.MaxHealth>200 then return true end
    return false
end

local HL={}
local HLPart={}
local HLBot={}
local HLBotPart={}

local function colorFor(k)
    if C.SP==1 then return k and C.KC or C.PC end
    if C.SP==2 then return Color3.fromRGB(255,0,0) end
    if C.SP==3 then return Color3.fromRGB(0,255,255) end
    return Color3.fromHSV(tick()%1,1,1)
end

local function applyColor(p)
    local c=p.Character
    if not c then
        if HL[p] then HL[p]:Destroy(); HL[p]=nil end
        if HLPart[p] then
            for _,b in pairs(HLPart[p]) do pcall(function() b:Destroy() end) end
            HLPart[p]=nil
        end
        return
    end
    local k=isKOne(p)
    local want=(p==pl) or (k and C.EK) or (not k and C.EP)
    if not want then
        if HL[p] then HL[p].Enabled=false end
        if HLPart[p] then for _,b in pairs(HLPart[p]) do pcall(function() b.Enabled=false end) end end
        return
    end
    local col
    if p==pl then col=C.LC else col=colorFor(k) end
    local ok=pcall(function()
        local h=HL[p]
        if not h or h.Parent~=c then
            if h then h:Destroy() end
            h=Instance.new("Highlight")
            h.Name="VD_HL"
            h.Adornee=c
            h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop
            h.FillTransparency=0.45
            h.OutlineTransparency=0
            h.FillColor=col
            h.OutlineColor=col
            h.Parent=c
            HL[p]=h
        else
            h.Enabled=true
            h.FillColor=col
            h.OutlineColor=col
        end
    end)
    if not ok or not HL[p] or not HL[p].Parent then
        local boxes=HLPart[p]
        if not boxes then boxes={}; HLPart[p]=boxes end
        for _,part in ipairs(c:GetDescendants()) do
            if part:IsA("BasePart") and part.Transparency<0.9 and part.Size.Magnitude<30 then
                local b=boxes[part]
                if not b or b.Parent~=part then
                    if b then b:Destroy() end
                    b=Instance.new("BoxHandleAdornment")
                    b.Adornee=part
                    b.AlwaysOnTop=true
                    b.Transparency=0.5
                    b.Size=part.Size+Vector3.new(0.1,0.1,0.1)
                    b.Color3=col
                    b.ZIndex=5
                    b.Parent=part
                    boxes[part]=b
                else
                    b.Enabled=true
                    b.Color3=col
                end
            end
        end
    end
end

local function applyColorNPC(m)
    if not m or not m.Parent then
        if HLBot[m] then HLBot[m]:Destroy(); HLBot[m]=nil end
        if HLBotPart[m] then
            for _,b in pairs(HLBotPart[m]) do pcall(function() b:Destroy() end) end
            HLBotPart[m]=nil
        end
        return
    end
    local k=isBotKiller(m)
    local want=(k and C.EK) or (not k and C.EP)
    if not want then
        if HLBot[m] then HLBot[m].Enabled=false end
        if HLBotPart[m] then for _,b in pairs(HLBotPart[m]) do pcall(function() b.Enabled=false end) end end
        return
    end
    local col=colorFor(k)
    local ok=pcall(function()
        local h=HLBot[m]
        if not h or h.Parent~=m then
            if h then h:Destroy() end
            h=Instance.new("Highlight")
            h.Name="VD_HLB"
            h.Adornee=m
            h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop
            h.FillTransparency=0.45
            h.OutlineTransparency=0
            h.FillColor=col
            h.OutlineColor=col
            h.Parent=m
            HLBot[m]=h
        else
            h.Enabled=true
            h.FillColor=col
            h.OutlineColor=col
        end
    end)
    if not ok or not HLBot[m] or not HLBot[m].Parent then
        local boxes=HLBotPart[m]
        if not boxes then boxes={}; HLBotPart[m]=boxes end
        for _,part in ipairs(m:GetDescendants()) do
            if part:IsA("BasePart") and part.Transparency<0.9 and part.Size.Magnitude<30 then
                local b=boxes[part]
                if not b or b.Parent~=part then
                    if b then b:Destroy() end
                    b=Instance.new("BoxHandleAdornment")
                    b.Adornee=part
                    b.AlwaysOnTop=true
                    b.Transparency=0.5
                    b.Size=part.Size+Vector3.new(0.1,0.1,0.1)
                    b.Color3=col
                    b.ZIndex=5
                    b.Parent=part
                    boxes[part]=b
                else
                    b.Enabled=true
                    b.Color3=col
                end
            end
        end
    end
end

local box=applyColor

local EF=Instance.new("Folder")
EF.Name="VD_E"
EF.Parent=W
local GM,GB={},{}

local function isG(n)
    if n:find("fridge") or n:find("door") or n:find("light") or n:find("lamp") or n:find("chair") or n:find("table") or n:find("sign") then return false end
    return n=="generator" or n:find("generator") or n:find("gen_") or n:find("_gen") or n:find("powerbox") or n:find("fusebox")
end

local function vp(pt)
    if pt.Transparency>0.95 then return false end
    if pt.Size.X>20 or pt.Size.Y>20 or pt.Size.Z>20 then return false end
    if pt.Size.X<0.3 or pt.Size.Y<0.3 or pt.Size.Z<0.3 then return false end
    return true
end

local function addG(o)
    if o:IsA("Model") then
        if GM[o] and GM[o].Parent then return end
        local bp,bv=nil,0
        for _,ch in ipairs(o:GetDescendants()) do
            if ch:IsA("BasePart") and vp(ch) then
                local v=ch.Size.X*ch.Size.Y*ch.Size.Z
                if v>bv then bv=v; bp=ch end
            end
        end
        if not bp then return end
        local b=Instance.new("BillboardGui")
        b.Adornee=bp
        b.AlwaysOnTop=true
        b.Size=UDim2.new(0,22,0,22)
        b.StudsOffset=Vector3.new(0,2.2,0)
        b.MaxDistance=math.huge
        b.Parent=EF
        local f=Instance.new("Frame",b)
        f.Size=UDim2.new(1,0,1,0)
        f.BackgroundColor3=C.GC
        f.BackgroundTransparency=0.15
        f.BorderSizePixel=0
        Instance.new("UICorner",f).CornerRadius=UDim.new(0,4)
        local l=Instance.new("TextLabel",f)
        l.Size=UDim2.new(1,0,1,0)
        l.BackgroundTransparency=1
        l.Text="G"
        l.TextColor3=Color3.fromRGB(20,20,20)
        l.Font=Enum.Font.GothamBold
        l.TextSize=12
        GM[o]=b
        for _,ch in ipairs(o:GetDescendants()) do
            if ch:IsA("BasePart") and vp(ch) and (not GB[ch] or not GB[ch].Parent) then
                local d=Instance.new("BoxHandleAdornment")
                d.Adornee=ch
                d.AlwaysOnTop=true
                d.Transparency=0.5
                d.Size=ch.Size+Vector3.new(0.15,0.15,0.15)
                d.Color3=C.GC
                d.Parent=EF
                GB[ch]=d
            end
        end
    elseif o:IsA("BasePart") and vp(o) and (not GM[o] or not GM[o].Parent) then
        local b=Instance.new("BillboardGui")
        b.Adornee=o
        b.AlwaysOnTop=true
        b.Size=UDim2.new(0,22,0,22)
        b.StudsOffset=Vector3.new(0,2.2,0)
        b.MaxDistance=math.huge
        b.Parent=EF
        local f=Instance.new("Frame",b)
        f.Size=UDim2.new(1,0,1,0)
        f.BackgroundColor3=C.GC
        f.BackgroundTransparency=0.15
        f.BorderSizePixel=0
        Instance.new("UICorner",f).CornerRadius=UDim.new(0,4)
        local l=Instance.new("TextLabel",f)
        l.Size=UDim2.new(1,0,1,0)
        l.BackgroundTransparency=1
        l.Text="G"
        l.TextColor3=Color3.fromRGB(20,20,20)
        l.Font=Enum.Font.GothamBold
        l.TextSize=12
        GM[o]=b
    end
end

local function isFixed(o)
    local m=o:IsA("Model") and o or o.Parent
    if not m then return false end
    local n=(o.Name.." "..m.Name):lower()
    if n:find("fixed") or n:find("done") or n:find("complete") or n:find("repaired") then return true end
    for _,obj in ipairs({m,o}) do
        local a=obj:GetAttribute("Fixed") or obj:GetAttribute("Completed") or obj:GetAttribute("Repaired") or obj:GetAttribute("Done")
        if a==true then return true end
    end
    local hasPrompt=false
    local promptActive=false
    for _,d in ipairs(m:GetDescendants()) do
        if d:IsA("ProximityPrompt") then hasPrompt=true; if d.Enabled then promptActive=true end end
        if d:IsA("BoolValue") then
            local dn=d.Name:lower()
            if (dn:find("fixed") or dn:find("done") or dn:find("complete") or dn:find("repair")) and d.Value then return true end
        end
        if d:IsA("NumberValue") then
            local dn=d.Name:lower()
            if (dn:find("progress") or dn:find("fix") or dn:find("repair")) and d.Value>=100 then return true end
        end
        if d:IsA("PointLight") or d:IsA("SpotLight") then
            local dn=d.Name:lower()
            if (dn:find("fix") or dn:find("done") or dn:find("complete")) and not d.Enabled then return true end
        end
        local a=d:GetAttribute("Fixed") or d:GetAttribute("Completed") or d:GetAttribute("Repaired")
        if a==true then return true end
    end
    if hasPrompt and not promptActive then return true end
    local anyVisible=false
    for _,ch in ipairs(m:GetDescendants()) do
        if ch:IsA("BasePart") and ch.Transparency<0.95 then anyVisible=true; break end
    end
    if not anyVisible then return true end
    return false
end

local function rmG(o)
    if GM[o] then pcall(function() GM[o]:Destroy() end); GM[o]=nil end
    for part,ad in pairs(GB) do
        if part and (part.Parent==o or (o:IsA("Model") and part:IsDescendantOf(o))) then
            pcall(function() ad:Destroy() end)
            GB[part]=nil
        end
    end
end

local function scanG()
    if not C.EG then
        for _,v in pairs(GM) do pcall(function() v:Destroy() end) end
        for _,v in pairs(GB) do pcall(function() v:Destroy() end) end
        GM,GB={},{}
        return
    end
    for obj,marker in pairs(GM) do
        if not obj or not obj.Parent then
            pcall(function() marker:Destroy() end)
            GM[obj]=nil
            for part,ad in pairs(GB) do
                if not part or not part.Parent then
                    pcall(function() ad:Destroy() end)
                    GB[part]=nil
                end
            end
        end
    end
    for _,o in ipairs(W:GetDescendants()) do
        if o:IsA("Model") or o:IsA("BasePart") then
            if isG(o.Name:lower()) then
                if isFixed(o) then rmG(o) else addG(o) end
            end
        end
    end
end

local Cone={}
local function mkCone(ch)
    if Cone[ch] then return end
    local hrp=ch:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local c=Instance.new("WedgePart")
    c.Name="VD_C"
    c.Anchored=false
    c.CanCollide=false
    c.Massless=true
    c.Transparency=0.5
    c.Color=C.KC
    c.Material=Enum.Material.Neon
    c.Size=Vector3.new(5,4,5)
    c.Parent=ch
    local w=Instance.new("WeldConstraint")
    w.Part0=hrp
    w.Part1=c
    w.Parent=c
    c.CFrame=hrp.CFrame*CFrame.new(0,-1.8,-1.8)
    Cone[ch]=c
end

local function zoom()
    pcall(function() pl.CameraMaxZoomDistance=C.ZM end)
end

local function sky()
    local a=L:FindFirstChildOfClass("Atmosphere")
    if not a then a=Instance.new("Atmosphere"); a.Parent=L end
    a.Density=0.25
    if C.SK==1 then a.Color=Color3.fromRGB(10,20,60); a.Decay=Color3.fromRGB(80,0,120)
    elseif C.SK==2 then a.Color=Color3.fromRGB(60,10,10); a.Decay=Color3.fromRGB(140,0,0)
    elseif C.SK==3 then a.Color=Color3.fromRGB(0,40,40); a.Decay=Color3.fromRGB(0,120,120) end
    local cc=L:FindFirstChild("VD_C") or Instance.new("ColorCorrectionEffect")
    cc.Name="VD_C"
    cc.Parent=L
    cc.TintColor=Color3.fromRGB(120,140,255)
    cc.Saturation=0.1
end

R.RenderStepped:Connect(function()
    if cam and cam.FieldOfView~=C.FOV then cam.FieldOfView=C.FOV end
end)

pl.CharacterAdded:Connect(function()
    task.wait(2)
    zoom()
end)

for _,p in ipairs(P:GetPlayers()) do
    p.CharacterAdded:Connect(function()
        task.wait(0.3)
        resolveKillers()
        pcall(applyColor,p)
    end)
end
P.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function()
        task.wait(0.3)
        resolveKillers()
        pcall(applyColor,p)
    end)
end)

task.spawn(function()
    while task.wait(0.5) do
        resolveKillers()
        for _,p in ipairs(P:GetPlayers()) do pcall(box,p) end
        for _,m in ipairs(getBots()) do pcall(applyColorNPC,m) end
        pcall(scanG)
        for _,p in ipairs(P:GetPlayers()) do
            if p~=pl and isKOne(p) and p.Character and C.EK then pcall(mkCone,p.Character) end
        end
        for _,m in ipairs(getBots()) do
            if isBotKiller(m) and C.EK then pcall(mkCone,m) end
        end
    end
end)

task.spawn(function()
    while task.wait(1) do
        if C.SFX then sky() end
        L.Brightness=C.FB and 2 or 1
        L.Ambient=C.AMB and Color3.fromRGB(255,255,255) or (C.FB and Color3.fromRGB(200,200,200) or Color3.fromRGB(70,70,70))
        L.OutdoorAmbient=C.AMB and Color3.fromRGB(255,255,255) or Color3.fromRGB(128,128,128)
        L.FogEnd=C.NF and 1e6 or 100000
        if C.NS then for _,o in ipairs(L:GetChildren()) do if o:IsA("Shadow") then o.Enabled=false end end end
        if C.NP then for _,o in ipairs(W:GetDescendants()) do if o:IsA("ParticleEmitter") or o:IsA("Fire") or o:IsA("Smoke") then o.Enabled=false end end end
        if C.LR then
            for _,o in ipairs(W:GetDescendants()) do
                if o:IsA("Decal") or o:IsA("Texture") then o.Transparency=0.4 end
            end
            pcall(function() settings().Rendering.QualityLevel=Enum.QualityLevel.Level01 end)
        else
            pcall(function() settings().Rendering.QualityLevel=Enum.QualityLevel.Automatic end)
        end
        local par=gp()
        local cr=par:FindFirstChild("VD_CR")
        if C.CR then
            if not cr then
                cr=Instance.new("ScreenGui")
                cr.Name="VD_CR"
                cr.ResetOnSpawn=false
                cr.Parent=par
                local dot=Instance.new("Frame",cr)
                dot.Size=UDim2.new(0,4,0,4)
                dot.Position=UDim2.new(0.5,-2,0.5,-2)
                dot.BackgroundColor3=Color3.fromRGB(255,255,255)
                dot.BorderSizePixel=0
            end
        else
            if cr then cr:Destroy() end
        end
    end
end)

_G.VD={C=C,P=P,pl=pl,isK=isK,isKOne=isKOne,resolveKillers=resolveKillers,box=box,scanG=scanG,zoom=zoom,sky=sky,gp=gp,mkCone=mkCone,getBots=getBots,isBotKiller=isBotKiller}
print("[VD] PART 1 OK")
local VD=_G.VD
local P=VD.P
local pl=VD.pl
local C=VD.C
local gp=VD.gp

local function buildGUI()
    local par=gp()
    if par:FindFirstChild("VD_G") then return end
    local G=Instance.new("ScreenGui")
    G.Name="VD_G"
    G.ResetOnSpawn=false
    G.DisplayOrder=999
    G.ZIndexBehavior=Enum.ZIndexBehavior.Sibling
    G.Parent=par

    local M=Instance.new("Frame",G)
    M.Size=UDim2.new(0,250,0,345)
    M.Position=UDim2.new(0.5,-125,0.5,-172)
    M.BackgroundColor3=Color3.fromRGB(18,18,22)
    M.BorderSizePixel=0
    M.Active=true
    Instance.new("UICorner",M).CornerRadius=UDim.new(0,8)

    local T=Instance.new("TextLabel",M)
    T.Size=UDim2.new(1,-50,0,22)
    T.Position=UDim2.new(0,8,0,0)
    T.BackgroundTransparency=1
    T.Text="VD v56"
    T.TextColor3=Color3.fromRGB(230,230,240)
    T.Font=Enum.Font.GothamBold
    T.TextSize=12
    T.TextXAlignment=Enum.TextXAlignment.Left

    local Mn=Instance.new("TextButton",M)
    Mn.Size=UDim2.new(0,18,0,18)
    Mn.Position=UDim2.new(1,-42,0,2)
    Mn.BackgroundColor3=Color3.fromRGB(40,40,48)
    Mn.Text="-"
    Mn.TextColor3=Color3.fromRGB(220,220,230)
    Instance.new("UICorner",Mn).CornerRadius=UDim.new(0,4)

    local Cl=Instance.new("TextButton",M)
    Cl.Size=UDim2.new(0,18,0,18)
    Cl.Position=UDim2.new(1,-22,0,2)
    Cl.BackgroundColor3=Color3.fromRGB(40,40,48)
    Cl.Text="x"
    Cl.TextColor3=Color3.fromRGB(220,220,230)
    Instance.new("UICorner",Cl).CornerRadius=UDim.new(0,4)

    local Fb=Instance.new("TextButton",G)
    Fb.Size=UDim2.new(0,38,0,38)
    Fb.Position=UDim2.new(0,12,0,58)
    Fb.BackgroundColor3=Color3.fromRGB(30,30,38)
    Fb.Text="VD"
    Fb.TextColor3=Color3.fromRGB(220,220,230)
    Fb.Visible=false
    Instance.new("UICorner",Fb).CornerRadius=UDim.new(0,8)

    Mn.MouseButton1Click:Connect(function() M.Visible=false; Fb.Visible=true end)
    Cl.MouseButton1Click:Connect(function() M.Visible=false; Fb.Visible=true end)
    Fb.MouseButton1Click:Connect(function() M.Visible=true; Fb.Visible=false end)

    local function tog(y,txt,init,cb)
        local b=Instance.new("TextButton",M)
        b.Size=UDim2.new(1,-14,0,22)
        b.Position=UDim2.new(0,7,0,y)
        b.BackgroundColor3=init and Color3.fromRGB(40,120,60) or Color3.fromRGB(40,40,48)
        b.Text=txt..": "..(init and "ON" or "OFF")
        b.TextColor3=Color3.fromRGB(220,220,230)
        b.Font=Enum.Font.Gotham
        b.TextSize=10
        b.TextXAlignment=Enum.TextXAlignment.Left
        Instance.new("UICorner",b).CornerRadius=UDim.new(0,5)
        local s=init
        b.MouseButton1Click:Connect(function()
            s=not s
            b.Text=txt..": "..(s and "ON" or "OFF")
            b.BackgroundColor3=s and Color3.fromRGB(40,120,60) or Color3.fromRGB(40,40,48)
            cb(s)
        end)
    end

    local y=26
    tog(y,"ESP Players",C.EP,function(v) C.EP=v end); y=y+24
    tog(y,"ESP Killer",C.EK,function(v) C.EK=v end); y=y+24
    tog(y,"ESP Generators",C.EG,function(v) C.EG=v; VD.scanG() end); y=y+24

    local skinNames={"Green","Red","Neon","Rainbow"}
    local sb=Instance.new("TextButton",M)
    sb.Size=UDim2.new(1,-14,0,22)
    sb.Position=UDim2.new(0,7,0,y)
    sb.BackgroundColor3=Color3.fromRGB(40,40,48)
    sb.Text="Skin: "..skinNames[C.SP]
    sb.TextColor3=Color3.fromRGB(220,220,230)
    sb.Font=Enum.Font.Gotham
    sb.TextSize=10
    sb.TextXAlignment=Enum.TextXAlignment.Left
    Instance.new("UICorner",sb).CornerRadius=UDim.new(0,5)
    sb.MouseButton1Click:Connect(function()
        C.SP=C.SP%4+1
        sb.Text="Skin: "..skinNames[C.SP]
        for _,p in ipairs(P:GetPlayers()) do pcall(VD.box,p) end
    end)
    y=y+24

    tog(y,"Sky FX",C.SFX,function(v) C.SFX=v end); y=y+24

    local skyNames={"Night","Blood","Neon"}
    local kb=Instance.new("TextButton",M)
    kb.Size=UDim2.new(1,-14,0,22)
    kb.Position=UDim2.new(0,7,0,y)
    kb.BackgroundColor3=Color3.fromRGB(40,40,48)
    kb.Text="Sky: "..skyNames[C.SK]
    kb.TextColor3=Color3.fromRGB(220,220,230)
    kb.Font=Enum.Font.Gotham
    kb.TextSize=10
    kb.TextXAlignment=Enum.TextXAlignment.Left
    Instance.new("UICorner",kb).CornerRadius=UDim.new(0,5)
    kb.MouseButton1Click:Connect(function()
        C.SK=C.SK%3+1
        kb.Text="Sky: "..skyNames[C.SK]
        VD.sky()
    end)
    y=y+24

    local funcs={
        {"Fullbright",C.FB,function(v) C.FB=v end},
        {"No Fog",C.NF,function(v) C.NF=v end},
        {"Ambient",C.AMB,function(v) C.AMB=v end},
        {"No Shadows",C.NS,function(v) C.NS=v end},
        {"No Particles",C.NP,function(v) C.NP=v end},
        {"Crosshair",C.CR,function(v) C.CR=v end},
        {"LowRes FPS",C.LR,function(v) C.LR=v end},
        {"Aimbot",C.AB,function(v) C.AB=v; if not v and _G.VD.AB then _G.VD.AB.Enabled=false; _G.VD.AB.Target=nil; _G.VD.AB.Hits=0 end end}
    }
    local col=0
    for _,f in ipairs(funcs) do
        local bx=Instance.new("TextButton",M)
        bx.Size=UDim2.new(0,109,0,22)
        bx.Position=UDim2.new(0,7+(col*113),0,y)
        bx.BackgroundColor3=f[2] and Color3.fromRGB(40,120,60) or Color3.fromRGB(40,40,48)
        bx.Text=f[1]..": "..(f[2] and "ON" or "OFF")
        bx.TextColor3=Color3.fromRGB(220,220,230)
        bx.Font=Enum.Font.Gotham
        bx.TextSize=9
        Instance.new("UICorner",bx).CornerRadius=UDim.new(0,5)
        local s=f[2]
        bx.MouseButton1Click:Connect(function()
            s=not s
            bx.Text=f[1]..": "..(s and "ON" or "OFF")
            bx.BackgroundColor3=s and Color3.fromRGB(40,120,60) or Color3.fromRGB(40,40,48)
            f[3](s)
        end)
        col=col+1
        if col>=2 then col=0; y=y+24 end
    end
    y=y+24

    local Fl=Instance.new("TextLabel",M)
    Fl.Size=UDim2.new(1,-14,0,12)
    Fl.Position=UDim2.new(0,7,0,y)
    Fl.BackgroundTransparency=1
    Fl.Text="FOV: "..C.FOV
    Fl.TextColor3=Color3.fromRGB(180,180,190)
    Fl.Font=Enum.Font.Gotham
    Fl.TextSize=10
    Fl.TextXAlignment=Enum.TextXAlignment.Left
    y=y+12

    local Fb2=Instance.new("Frame",M)
    Fb2.Size=UDim2.new(1,-14,0,8)
    Fb2.Position=UDim2.new(0,7,0,y)
    Fb2.BackgroundColor3=Color3.fromRGB(40,40,48)
    Fb2.BorderSizePixel=0
    Instance.new("UICorner",Fb2).CornerRadius=UDim.new(0,4)
    local Ff=Instance.new("Frame",Fb2)
    Ff.Size=UDim2.new((C.FOV-60)/60,0,1,0)
    Ff.BackgroundColor3=Color3.fromRGB(80,140,220)
    Ff.BorderSizePixel=0
    Instance.new("UICorner",Ff).CornerRadius=UDim.new(0,4)
    local Fbt=Instance.new("TextButton",Fb2)
    Fbt.Size=UDim2.new(1,0,1,0)
    Fbt.BackgroundTransparency=1
    Fbt.Text=""
    local dr=false
    Fbt.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=true end end)
    Fbt.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dr=false end end)
    Fbt.InputChanged:Connect(function(i)
        if dr and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            local r=math.clamp((i.Position.X-Fb2.AbsolutePosition.X)/Fb2.AbsoluteSize.X,0,1)
            C.FOV=math.floor(60+r*60)
            Fl.Text="FOV: "..C.FOV
            Ff.Size=UDim2.new(r,0,1,0)
        end
    end)
    y=y+18

    local Zb=Instance.new("TextButton",M)
    Zb.Size=UDim2.new(0,100,0,22)
    Zb.Position=UDim2.new(0,7,0,y)
    Zb.BackgroundColor3=Color3.fromRGB(50,50,60)
    Zb.Text="Zoom: "..C.ZM
    Zb.TextColor3=Color3.fromRGB(220,220,230)
    Instance.new("UICorner",Zb).CornerRadius=UDim.new(0,5)
    Zb.MouseButton1Click:Connect(function()
        C.ZM=(C.ZM==35) and 60 or 35
        Zb.Text="Zoom: "..C.ZM
        VD.zoom()
    end)

    local DL=Instance.new("TextLabel",G)
    DL.Name="DL"
    DL.Size=UDim2.new(0,170,0,26)
    DL.Position=UDim2.new(1,-180,0,58)
    DL.BackgroundColor3=Color3.fromRGB(18,18,22)
    DL.BackgroundTransparency=0.05
    DL.Text="Killer: --"
    DL.TextColor3=Color3.fromRGB(255,60,60)
    DL.Font=Enum.Font.GothamBold
    DL.TextSize=13
    Instance.new("UICorner",DL).CornerRadius=UDim.new(0,6)

    task.spawn(function()
        while task.wait(0.2) do
            if not G or not G.Parent then break end
            local mh=pl.Character and pl.Character:FindFirstChild("HumanoidRootPart")
            local md=nil
            if mh then
                for _,p in ipairs(P:GetPlayers()) do
                    if p~=pl and VD.isKOne(p) and p.Character then
                        local h=p.Character:FindFirstChild("HumanoidRootPart")
                        if h then
                            local d=(h.Position-mh.Position).Magnitude
                            if not md or d<md then md=d end
                        end
                    end
                end
                for _,m in ipairs(VD.getBots()) do
                    if VD.isBotKiller(m) then
                        local h=m:FindFirstChild("HumanoidRootPart")
                        if h then
                            local d=(h.Position-mh.Position).Magnitude
                            if not md or d<md then md=d end
                        end
                    end
                end
            end
            DL.Text=md and string.format("Killer: %.0f",md) or "Killer: --"
        end
    end)
end

buildGUI()

task.spawn(function()
    while task.wait(0.2) do
        local par=gp()
        if not par:FindFirstChild("VD_G") then
            pcall(buildGUI)
        else
            local g=par.VD_G
            if not g:FindFirstChild("DL") then pcall(buildGUI) end
        end
    end
end)

print("[VD] PART 2 OK")
local VD=_G.VD
local P=VD.P
local pl=VD.pl
local C=VD.C
local gp=VD.gp
local W=game:GetService("Workspace")
local U=game:GetService("UserInputService")
local R=game:GetService("RunService")

local AB={Enabled=false,Target=nil,Hits=0,AutoNext=true,LastAttackTick=0}
_G.VD.AB=AB

local function isDownChar(ch)
    if not ch then return true end
    local hum=ch:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health<=0 then return true end
    return false
end

local function getTargetChar(t)
    if not t then return nil end
    if t:IsA("Player") then return t.Character end
    return t
end

local function getAllEnemies()
    local list={}
    for _,p in ipairs(P:GetPlayers()) do
        if p~=pl and p.Character and not isDownChar(p.Character) then
            table.insert(list, p)
        end
    end
    if VD.getBots then
        for _,m in ipairs(VD.getBots()) do
            if m~=pl.Character and not isDownChar(m) then
                table.insert(list, m)
            end
        end
    end
    return list
end

local function pickTargetByScreen()
    local cam=W.CurrentCamera
    if not cam then return nil end
    local vp=U:GetViewportSize()
    local center=Vector2.new(vp.X/2, vp.Y/2)
    local best,bd=nil, math.huge
    for _,t in ipairs(getAllEnemies()) do
        local ch=getTargetChar(t)
        if ch then
            local hrp=ch:FindFirstChild("HumanoidRootPart")
            if hrp then
                local sp,onScreen=cam:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    local d=(Vector2.new(sp.X,sp.Y)-center).Magnitude
                    if d<bd then bd=d; best=t end
                end
            end
        end
    end
    return best
end

local function findTargetAt(pos)
    local cam=W.CurrentCamera
    if not cam then return nil end
    local best,bd=nil, 90
    for _,t in ipairs(getAllEnemies()) do
        local ch=getTargetChar(t)
        if ch then
            local hrp=ch:FindFirstChild("HumanoidRootPart")
            if hrp then
                local sp,onScreen=cam:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    local d=(Vector2.new(sp.X,sp.Y)-pos).Magnitude
                    if d<bd then bd=d; best=t end
                end
            end
        end
    end
    return best
end

U.InputBegan:Connect(function(input,processed)
    if not C.AB then return end
    if not AB.Enabled then return end
    if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
        local pos=Vector2.new(input.Position.X,input.Position.Y)
        local t=findTargetAt(pos)
        if t then
            AB.Target=t
            AB.Hits=0
        end
    end
end)

R.RenderStepped:Connect(function()
    if not C.AB then return end
    if not AB.Enabled then return end

    local ch=getTargetChar(AB.Target)
    if not ch or isDownChar(ch) then
        AB.Target=pickTargetByScreen()
        AB.Hits=0
        ch=getTargetChar(AB.Target)
        if not ch then return end
    end

    local hrp=ch:FindFirstChild("HumanoidRootPart")
    local myCh=pl.Character
    local myHrp=myCh and myCh:FindFirstChild("HumanoidRootPart")
    if not hrp or not myHrp then return end

    local dir=hrp.Position-myHrp.Position
    local flat=Vector3.new(dir.X,0,dir.Z)
    if flat.Magnitude>0.1 then
        myHrp.CFrame=CFrame.lookAt(myHrp.Position,myHrp.Position+flat.Unit)
    end
    local cam=W.CurrentCamera
    if cam then cam.CFrame=CFrame.lookAt(cam.CFrame.Position,hrp.Position) end

    if flat.Magnitude<6 then
        if tick()-AB.LastAttackTick>0.5 then
            AB.LastAttackTick=tick()
            AB.Hits=AB.Hits+1
            if AB.Hits>=2 then
                if AB.AutoNext then
                    AB.Target=pickTargetByScreen()
                else
                    AB.Target=nil
                end
                AB.Hits=0
            end
        end
    end
end)

task.spawn(function()
    while task.wait(0.5) do
        local nowK=VD.isK(pl)
        AB.Enabled = (nowK and C.AB)
    end
end)

pl.CharacterAdded:Connect(function()
    AB.Target=nil
    AB.Hits=0
end)

local function buildAB()
    local par=gp()
    if par:FindFirstChild("VD_AB") then return end
    local g=Instance.new("ScreenGui")
    g.Name="VD_AB"
    g.ResetOnSpawn=false
    g.DisplayOrder=998
    g.Parent=par
    local lbl=Instance.new("TextLabel",g)
    lbl.Name="Target"
    lbl.Size=UDim2.new(0,220,0,24)
    lbl.Position=UDim2.new(0.5,-110,0,10)
    lbl.BackgroundColor3=Color3.fromRGB(18,18,22)
    lbl.BackgroundTransparency=0.2
    lbl.Text="AB: OFF"
    lbl.TextColor3=Color3.fromRGB(255,220,0)
    lbl.Font=Enum.Font.GothamBold
    lbl.TextSize=12
    Instance.new("UICorner",lbl).CornerRadius=UDim.new(0,6)
    task.spawn(function()
        while task.wait(0.2) do
            if not g or not g.Parent then break end
            if C.AB and AB.Enabled and AB.Target then
                lbl.Text=string.format("AB: %s [%d/2]",AB.Target.Name,AB.Hits)
            elseif C.AB and AB.Enabled then
                lbl.Text="AB: ON (auto)"
            else
                lbl.Text="AB: OFF"
            end
        end
    end)
end

buildAB()

task.spawn(function()
    while task.wait(0.2) do
        local par=gp()
        if not par:FindFirstChild("VD_AB") then pcall(buildAB) end
    end
end)

VD.resolveKillers()
VD.sky()
pcall(VD.scanG)
print("[VD] PART 3 OK - v56")
