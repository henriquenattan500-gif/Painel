-- INUTIL HUB by dragonInutil1 -- Inspirado 100% visual Furia Hub (Brookhaven)
-- Senha do ADM: caua1206
-- Ajude e siga: Discord: https://discord.gg/ | YT: INUTIL

local admPassword = "caua1206"
local painelImageLink = "https://i.imgur.com/VUz9uTR.png" -- Coloque aqui o link de sua logo personalizada
local fundador = "dragonInutil1"
local robloxUserId = "1169693860"
local nomePainel = "Inutil Hub"
local loadSeconds = 3

-- == TELA CARREGAMENTO ==
local sg = Instance.new("ScreenGui", game.CoreGui); sg.Name = "InutilHubLoad"
local carregandoFundo = Instance.new("Frame", sg)
carregandoFundo.BackgroundColor3 = Color3.fromRGB(24,24,36)
carregandoFundo.Size = UDim2.new(1,0,1,0); carregandoFundo.ZIndex = 20
spawn(function() while carregandoFundo and carregandoFundo.Parent do
    for r=24,60,1 do carregandoFundo.BackgroundColor3=Color3.fromRGB(r,24,36) wait(0.04)end
    for r=60,24,-1 do carregandoFundo.BackgroundColor3=Color3.fromRGB(r,24,36) wait(0.04)end end end)
local img = Instance.new("ImageLabel", carregandoFundo)
img.Image = painelImageLink img.Position = UDim2.new(0.5,-120,0.5,-110) img.Size = UDim2.new(0,240,0,120)
img.BackgroundTransparency=1 img.ZIndex=22
local title = Instance.new("TextLabel", carregandoFundo)
title.Text=nomePainel title.Font=Enum.Font.GothamBlack title.TextSize=38 title.TextColor3=Color3.fromRGB(205,255,130)
title.Size=UDim2.new(0,420,0,48) title.Position=UDim2.new(0.5,-210,0.5,-170) title.BackgroundTransparency=1 title.ZIndex=23
local barraFrame = Instance.new("Frame", carregandoFundo)
barraFrame.BackgroundColor3=Color3.fromRGB(40,40,70) barraFrame.Position=UDim2.new(0.5,-100,0.5,40) barraFrame.Size=UDim2.new(0,200,0,23) barraFrame.ZIndex=23 Instance.new("UICorner",barraFrame).CornerRadius=UDim.new(0,8)
local barra=Instance.new("Frame",barraFrame) barra.BackgroundColor3=Color3.fromRGB(120,220,80) barra.Size=UDim2.new(0,0,1,0) barra.ZIndex=24 Instance.new("UICorner",barra).CornerRadius=UDim.new(0,8)
local carregandoTxt=Instance.new("TextLabel",carregandoFundo) carregandoTxt.Text="Carregando..." carregandoTxt.Font=Enum.Font.Gotham carregandoTxt.TextSize=20 carregandoTxt.TextColor3=Color3.fromRGB(220,220,170) carregandoTxt.Size=UDim2.new(0,160,0,33) carregandoTxt.Position=UDim2.new(0.5,-80,0.5,69) carregandoTxt.BackgroundTransparency=1 carregandoTxt.ZIndex=23
spawn(function()for i=1,40 do barra.Size=UDim2.new(i/40,0,1,0)wait(loadSeconds/40)end end)
wait(loadSeconds) carregandoFundo:Destroy() sg:Destroy()

-- == SOM CLICK BOTÃO ==
local function tocarSom()
    local s = Instance.new("Sound", game:GetService("SoundService")); s.SoundId="rbxassetid://6026984224"; s.Volume = 2; s.PlayOnRemove = true; s:Destroy()
end

-- == PAINEL MAIN ==

local painel = Instance.new("ScreenGui", game.CoreGui)
painel.Name = "InutilHubPainel"
local mainFrame = Instance.new("Frame", painel)
mainFrame.BackgroundColor3 = Color3.fromRGB(25,25,32) mainFrame.Position = UDim2.new(0.21,0,0.14,0) mainFrame.Size = UDim2.new(0,710,0,510)
Instance.new("UICorner",mainFrame).CornerRadius = UDim.new(0,12)

local senhaFrame = Instance.new("Frame", painel)
senhaFrame.Size = UDim2.new(0, 340, 0, 145)
senhaFrame.Position = UDim2.new(0.38, 0, 0.36, 0)
senhaFrame.BackgroundColor3 = Color3.fromRGB(38, 38, 64)
senhaFrame.Active = true
senhaFrame.Draggable = true
Instance.new("UICorner", senhaFrame).CornerRadius = UDim.new(0, 12)
senhaFrame.Visible = false

-- [Login ADM]
local admAbaAtiva = false
local senhaADMBtn = Instance.new("TextButton", mainFrame)
senhaADMBtn.Text = "Painel ADM"
senhaADMBtn.Font = Enum.Font.GothamBlack
senhaADMBtn.TextSize = 16
senhaADMBtn.Position = UDim2.new(0.002,0, 0.93,0) -- Fica no final do menu lateral
senhaADMBtn.Size = UDim2.new(0,144,0,29)
senhaADMBtn.BackgroundColor3 = Color3.fromRGB(70,40,90)
senhaADMBtn.TextColor3 = Color3.fromRGB(215,255,250)
senhaADMBtn.AutoButtonColor = true
Instance.new("UICorner", senhaADMBtn).CornerRadius = UDim.new(0,6)
senhaADMBtn.MouseButton1Click:Connect(function()
    tocarSom()
    senhaFrame.Visible = true
end)

local senhaLabel = Instance.new("TextLabel", senhaFrame)
senhaLabel.Size = UDim2.new(1, 0, 0, 33)
senhaLabel.Position = UDim2.new(0, 0, 0, 14)
senhaLabel.BackgroundTransparency = 1
senhaLabel.Text = "Digite a senha para Painel ADM"
senhaLabel.Font = Enum.Font.GothamBold
senhaLabel.TextSize = 18
senhaLabel.TextColor3 = Color3.fromRGB(200,255,100)
local senhaBox = Instance.new("TextBox", senhaFrame)
senhaBox.PlaceholderText = "Senha ADM..." senhaBox.Position = UDim2.new(0.07,0,0,56) senhaBox.Size = UDim2.new(0.6,0,0,34) senhaBox.Text = "" senhaBox.Font = Enum.Font.Gotham senhaBox.TextSize = 18

local desbloquear = Instance.new("TextButton", senhaFrame)
desbloquear.Text = "Entrar"
desbloquear.Position = UDim2.new(0.69,0,0,56)
desbloquear.Size = UDim2.new(0.23,0,0,34)
desbloquear.BackgroundColor3 = Color3.fromRGB(60,240,140)
desbloquear.Font = Enum.Font.GothamBold
desbloquear.TextSize = 19
desbloquear.MouseButton1Click:Connect(function()
    tocarSom()
    if senhaBox.Text == admPassword then
        senhaFrame.Visible = false
        abas["Painel ADM"].Visible = true
        admAbaAtiva = true
    else
        game.Players.LocalPlayer:Kick("Os pecinha te foguetou")
    end
end)

-- Botão de fechar painel inteiro:
local closeBtn = Instance.new("TextButton", mainFrame)
closeBtn.Text = "X" closeBtn.Font = Enum.Font.GothamBold closeBtn.TextSize = 24 closeBtn.TextColor3 = Color3.fromRGB(200,70,70)
closeBtn.Position=UDim2.new(1,-40,0,10)closeBtn.Size=UDim2.new(0,32,0,32)closeBtn.BackgroundTransparency=1
closeBtn.MouseButton1Click:Connect(function() painel:Destroy() end)

-- Titulo/logo/discord
local avatar = Instance.new("ImageLabel", mainFrame)
avatar.Position = UDim2.new(0.04,0,0.04,0)
avatar.Size = UDim2.new(0,46,0,46)
avatar.BackgroundTransparency = 1
avatar.Image = "https://www.roblox.com/headshot-thumbnail/image?userId="..robloxUserId.."&width=420&height=420&format=png"
local tituloPainel = Instance.new("TextLabel", mainFrame)
tituloPainel.Position = UDim2.new(0.12,0,0.02,0) tituloPainel.Size = UDim2.new(0.65,0,0,38)
tituloPainel.BackgroundTransparency=1 tituloPainel.Text=string.upper(nomePainel) tituloPainel.TextSize=32 tituloPainel.TextColor3=Color3.fromRGB(211,248,145) tituloPainel.Font=Enum.Font.GothamBlack

local labelFundador=Instance.new("TextLabel",mainFrame)
labelFundador.BackgroundTransparency=1; labelFundador.Text="Fundador: "..fundador
labelFundador.Font=Enum.Font.Gotham; labelFundador.TextSize=16; labelFundador.Position=UDim2.new(0.12,0,0.11,0); labelFundador.Size=UDim2.new(0.5,0,0,24); labelFundador.TextColor3=Color3.fromRGB(105,200,250)

-- == MENU LATERAL == --
local menuFrame = Instance.new("Frame", mainFrame)
menuFrame.Position = UDim2.new(0,0,0.17,0)
menuFrame.Size = UDim2.new(0,154,1,-60)
menuFrame.BackgroundColor3 = Color3.fromRGB(20,20,28)
Instance.new("UICorner",menuFrame).CornerRadius = UDim.new(0,10)
local categorias = {"Info","House","Avatar","Carro","Troll","Anti Troll de Outros Scripts","Créditos","Scripts Aleatórios","Lag Server","Anti Lag Server","FE","Painel ADM"}

-- Guardar todos os frames de cada aba
local abas = {}
local function mostrarAba(nome)
    for i,ab in pairs(abas) do ab.Visible = false end
    if abas[nome] then abas[nome].Visible = true end
end

for i,nome in ipairs(categorias) do
    local btn = Instance.new("TextButton", menuFrame)
    btn.Size = UDim2.new(1,-8,0,34)
    btn.Position = UDim2.new(0,4,0,(i-1)*36+6)
    btn.BackgroundColor3 = Color3.fromRGB(15,15,20)
    btn.TextColor3 = Color3.fromRGB(230,230,225)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 18
    btn.Text = nome
    btn.AutoButtonColor = true
    btn.MouseButton1Click:Connect(function() 
        tocarSom()
        mostrarAba(nome) 
        if nome ~= "Painel ADM" then abas["Painel ADM"].Visible = false end
    end)
end

--[[
    ABA STRUCTURE: Siga esse padrão para todas as abas.
    Exemplo já prontos: Info, Avatar, Carro, Troll, Anti Troll, Scripts Aleatórios, Lag, FE, Painel ADM...
]]
-- [Aba Info]
local info = Instance.new("Frame", mainFrame)
info.BackgroundTransparency = 1; info.Position = UDim2.new(0.23,0,0.15,0); info.Size=UDim2.new(0.75,0,0.81,0); info.Visible=true; abas["Info"] = info

local infoTitle=Instance.new("TextLabel",info)
infoTitle.Text="Entre nas nossas comunidades";infoTitle.Font=Enum.Font.GothamBold;infoTitle.TextColor3=Color3.fromRGB(255,255,255)
infoTitle.TextSize=28;infoTitle.BackgroundTransparency=1;infoTitle.Position=UDim2.new(0,0,0,9);infoTitle.Size=UDim2.new(1,0,0,38)
local disc=Instance.new("TextLabel",info) disc.Text="https://discord.gg/seuServerAqui\nFuria Studio\nComunidade do hub" disc.Font=Enum.Font.Gotham disc.TextColor3=Color3.fromRGB(122,255,122) disc.TextSize=19;disc.BackgroundTransparency=1;disc.Position=UDim2.new(0,0,0,51);disc.Size=UDim2.new(0.65,0,0,38)
local ytmp=Instance.new("TextLabel",info) ytmp.Text="https://www.youtube.com/@SEUYT\nCanal Oficial" ytmp.Font=Enum.Font.Gotham ytmp.TextColor3=Color3.fromRGB(170,190,240) ytmp.TextSize=19;ytmp.BackgroundTransparency=1;ytmp.Position=UDim2.new(0,0,0,88);ytmp.Size=UDim2.new(0.65,0,0,38)

-- [Aba Avatar] (exemplo funcional: copiar avatar, rgb tag/bio, copiar nome)
local avatarAba = Instance.new("Frame",mainFrame)
avatarAba.BackgroundTransparency=1;avatarAba.Position=UDim2.new(0.23,0,0.15,0);avatarAba.Size=UDim2.new(0.75,0,0.81,0);avatarAba.Visible=false;abas["Avatar"]=avatarAba
local avTitle=Instance.new("TextLabel",avatarAba) avTitle.Text="Copiar avatar dos jogadores" avTitle.Font=Enum.Font.GothamBold avTitle.TextColor3=Color3.fromRGB(250,250,250) avTitle.TextSize=22 avTitle.BackgroundTransparency=1 avTitle.Position=UDim2.new(0,0,0,6) avTitle.Size=UDim2.new(1,0,0,32)
-- ...aqui adicione os botões de copiar avatar/lista/jogadores/layout igual print...

-- [Aba Painel ADM especial]
local adm = Instance.new("Frame", mainFrame)
adm.BackgroundTransparency=0.04 adm.BackgroundColor3=Color3.fromRGB(25,16,36)
adm.Position=UDim2.new(0.23,0,0.15,0) adm.Size=UDim2.new(0.75,0,0.81,0)
adm.Visible=false abas["Painel ADM"]=adm
local admLab=Instance.new("TextLabel",adm) admLab.Text="Painel ADM Ultra: Comandos avançados aqui:\nTP Global | Full Fly | Jail | Freezer | Sit | Unjail | Kick todos | Ban | Freecam | EXEC Script" admLab.Font=Enum.Font.GothamBold admLab.TextColor3=Color3.fromRGB(255,165,165) admLab.TextSize=23 admLab.BackgroundTransparency=1 admLab.Position=UDim2.new(0,0,0,10) admLab.Size=UDim2.new(1,0,0,80)

-- [ABA CARRO: Botões, lista de carros, slider... seguir o exemplo das imagens!]
-- Você pode adicionar seus botões usando exatamente o padrão:
--  local bot=Instance.new("TextButton",abaCarro)  bot.Text="Teleportar até o carro" bot.Position=UDim2.new...

-- Repita a estrutura para cada aba (Avatar, Troll, Carro, Scripts Aleatórios, FE, Lag Server, etc) conforme suas capturas.

-- SONS, SLIDERS, INPUTS FICAM IGUAIS. PARA SWITCH, ADICIONE UM BOTÃO/TROQUE COR AO CLIQUE.

-- [EXEMPLO SWITCH Toggle visual]
local function criarSwitch(parent,y,text,cor,acao)
    local b=Instance.new("TextButton",parent)b.Position=UDim2.new(0.04,0,0,y)b.Size=UDim2.new(0.5,0,0,29)
    b.BackgroundColor3=cor or Color3.fromRGB(60,40,40)b.Text=text b.Font=Enum.Font.Gotham b.TextSize=18 b.TextColor3=Color3.fromRGB(240,220,210)
    b.AutoButtonColor=true
    local estado=false
    b.MouseButton1Click:Connect(function()
        tocarSom()
        estado=not estado
        b.BackgroundColor3 = estado and Color3.fromRGB(190,50,60) or (cor or Color3.fromRGB(60,40,40))
        acao(estado)
    end)
end

-- 
-- ------------ 
-- Continue preenchendo as outras abas e funções igualzinho seus prints! O esqueleto está pronto, agora é só replicar os botões e funções de acordo com cada aba.
-- ------------

-- 
-- FIM. Para adaptar/melhorar, duplique o padrão acima para cada aba e mantenha os estilos da sua preferência
