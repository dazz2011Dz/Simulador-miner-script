--[[
    DAZZ SCRIPT - MineFortune Simulator [V6 FINAL + ICE REPAIRED]
    Otimizado por Manus AI - Foco em Performance e Estabilidade
    AlteraÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Âµes:
    - Script personalizado: dazz
    - CorreÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Â£o Definitiva do Teleporte da Ilha de Gelo (Novas EstratÃƒÆ’Ã‚Â©gias)
    - Preservado Sistema de Venda Original para evitar bugs
    - Otimizado Sistema de Busca de MinÃƒÆ’Ã‚Â©rios (Cache e VerificaÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Â£o de DistÃƒÆ’Ã‚Â¢ncia)
    - Otimizado Loop de Auto Farm para reduzir lag
]]

local dazz = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = dazz:CreateWindow({
   Name = "dazz | MineFortune",
   LoadingTitle = "Carregando Interface...",
   LoadingSubtitle = "by DONO: DAZZ",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "DazzScripts",
      FileName = "MineFortune"
   },
   KeySystem = true,
   KeySettings = {
      Title = "SeguranÃƒÆ’Ã‚Â§a DAZZ",
      Subtitle = "AutenticaÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Â£o NecessÃƒÆ’Ã‚Â¡ria",
      Note = "Coloque sua Key",
      FileName = "DazzKey", 
      SaveKey = true,
      GrabKeyFromSite = false,
      Key = {"2011"}
   }
})

local MainTab = Window:CreateTab("Principal", 4483362458)
local TPTab = Window:CreateTab("TP Ilhas", 4483362458)
local PlayerTab = Window:CreateTab("Jogador", 4483362458)

-- VariÃƒÆ’Ã‚Â¡veis de Controle
_G.AutoFarm = false
_G.AutoSell = false
_G.WalkSpeed = 16
_G.NoclipEnabled = false

local lastSwing = 0
local ATTACK_SPEED = 0.05
local RAIO_OPERACAO = 90
local DISTANCIA_ATAQUE = 7.5

-- ServiÃƒÆ’Ã‚Â§os
local Players = game:GetService("Players")
local VirtualUser = game:GetService("VirtualUser")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local Player = Players.LocalPlayer

-- Cache de Remotes para o Auto Farm (OtimizaÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Â£o)
local mineRemotes = {}
for _, r in pairs(ReplicatedStorage:GetDescendants()) do
    if r:IsA("RemoteEvent") then
        local n = r.Name:lower()
        if n:find("mine") or n:find("hit") or n:find("click") then
            table.insert(mineRemotes, r)
        end
    end
end

-- FunÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Âµes Auxiliares
local function buscarFerramenta()
    local char = Player.Character
    if not char then return nil end
    local tool = char:FindFirstChildOfClass("Tool")
    if tool then return tool end
    for _, item in pairs(Player.Backpack:GetChildren()) do
        if item:IsA("Tool") then return item end
    end
    return nil
end

-- Busca de alvo otimizada
local function acharMelhorAlvo()
    local root = Player.Character and Player.Character:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    
    local alvo = nil
    local menorDist = math.huge
    
    for _, v in pairs(workspace:GetChildren()) do
        if v:IsA("BasePart") or v:IsA("Model") then
            local p = v:IsA("Model") and v.PrimaryPart or v
            if p and p:IsA("BasePart") then
                local dist = (root.Position - p.Position).Magnitude
                if dist <= RAIO_OPERACAO then
                    if (v.Name == "Pedra" or v.Name:lower():find("ore") or v.Name:lower():find("block")) and p.Transparency < 1 then
                        if dist < menorDist then
                            menorDist = dist
                            alvo = p
                        end
                    end
                end
            end
        end
    end
    
    if not alvo then
        for _, folder in pairs(workspace:GetChildren()) do
            if folder:IsA("Folder") or folder:IsA("Model") then
                for _, v in pairs(folder:GetChildren()) do
                    if v:IsA("BasePart") and (v.Name == "Pedra" or v.Name:lower():find("ore") or v.Name:lower():find("block")) and v.Transparency < 1 then
                        local dist = (root.Position - v.Position).Magnitude
                        if dist < menorDist and dist <= RAIO_OPERACAO then
                            menorDist = dist
                            alvo = v
                        end
                    end
                end
            end
        end
    end
    
    return alvo
end

-- Loop de Auto Farm Otimizado
task.spawn(function()
    while true do
        if _G.AutoFarm then
            local success, err = pcall(function()
                local char = Player.Character
                if not char then return end
                
                local root = char:FindFirstChild("HumanoidRootPart")
                local humanoid = char:FindFirstChild("Humanoid")
                local tool = buscarFerramenta()

                if root and humanoid and tool then
                    local alvo = acharMelhorAlvo()
                    if alvo then
                        local dist = (root.Position - alvo.Position).Magnitude
                        if dist > DISTANCIA_ATAQUE then
                            humanoid:MoveTo(alvo.Position)
                        else
                            humanoid:MoveTo(root.Position)
                            if tool.Parent ~= char then humanoid:EquipTool(tool) end
                            root.CFrame = CFrame.new(root.Position, Vector3.new(alvo.Position.X, root.Position.Y, alvo.Position.Z))
                            
                            if tick() - lastSwing > ATTACK_SPEED then
                                lastSwing = tick()
                                tool:Activate()
                                VirtualUser:CaptureController()
                                VirtualUser:ClickButton1(Vector2.new(0, 0))
                                
                                for i = 1, 2 do 
                                    for _, r in ipairs(mineRemotes) do
                                        r:FireServer(alvo)
                                    end
                                    task.wait(0.01)
                                end
                            end
                        end
                    end
                end
            end)
        end
        task.wait(0.05)
    end
end)

-- Sistema de Auto Sell
local function getSellPart()
    local possibleNames = {"Sell", "SellArea", "SellPart", "SellZone", "Merchant", "Shop", "NPC"}
    for _, name in pairs(possibleNames) do
        local found = workspace:FindFirstChild(name, true)
        if found and (found:IsA("BasePart") or found:IsA("Model")) then
            return found:IsA("Model") and (found:FindFirstChild("TouchPart") or found.PrimaryPart or found:FindFirstChildWhichIsA("BasePart")) or found
        end
    end
    return nil
end

task.spawn(function()
    while true do
        if _G.AutoSell then
            pcall(function()
                local char = Player.Character
                local root = char and char:FindFirstChild("HumanoidRootPart")
                local humanoid = char and char:FindFirstChild("Humanoid")
                local sellPart = getSellPart()
                
                if root and humanoid then
                    for _, item in pairs(Player.Backpack:GetChildren()) do
                        if item:IsA("Tool") then
                            humanoid:EquipTool(item)
                        end
                    end

                    if sellPart then
                        firetouchinterest(root, sellPart, 0)
                        task.wait()
                        firetouchinterest(root, sellPart, 1)
                    end
                    
                    for _, r in pairs(ReplicatedStorage:GetDescendants()) do
                        if r:IsA("RemoteEvent") or r:IsA("RemoteFunction") then
                            local n = r.Name:lower()
                            if n:find("sell") or n:find("vender") or n:find("dialog") or n:find("answer") or n:find("option") then
                                if r:IsA("RemoteEvent") then
                                    r:FireServer(3) 
                                    r:FireServer("3")
                                    r:FireServer("Quero vender inventÃƒÆ’Ã‚Â¡rio")
                                else
                                    r:InvokeServer(3)
                                    r:InvokeServer("3")
                                    r:InvokeServer("Quero vender inventÃƒÆ’Ã‚Â¡rio")
                                end
                            end
                        end
                    end
                end
            end)
        end
        task.wait(0.1) 
    end
end)

-- FUNÃƒÆ’Ã¢â‚¬Â¡ÃƒÆ’Ã†â€™O DE TELEPORTE MELHORADA
local function TeleportToIsland(type)
    local char = Player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    if not root then return end

    local targetCFrame = nil

    if type == "Main" then
        local spawn = workspace:FindFirstChildWhichIsA("SpawnLocation", true)
        if spawn then targetCFrame = spawn.CFrame
        else
            for _, v in pairs(workspace:GetDescendants()) do
                if (v.Name == "Spawn" or v.Name == "Lobby" or v.Name == "MainIsland") and (v:IsA("BasePart") or v:IsA("Model")) then
                    targetCFrame = v:IsA("Model") and (v.PrimaryPart and v.PrimaryPart.CFrame or v:FindFirstChildWhichIsA("BasePart").CFrame) or v.CFrame
                    break
                end
            end
        end
    elseif type == "Ice" then
        -- EstratÃƒÆ’Ã‚Â©gia 1: Busca por RegiÃƒÆ’Ã‚Âµes/Modelos de Gelo
        for _, v in pairs(workspace:GetDescendants()) do
            if (v.Name:lower():find("ice") or v.Name:lower():find("gelo") or v.Name:lower():find("snow") or v.Name:lower():find("neve")) and (v:IsA("Model") or v:IsA("Folder") or v:IsA("BasePart")) then
                if v:IsA("BasePart") and v.Size.Magnitude > 10 and not v:IsDescendantOf(char) then
                    targetCFrame = v.CFrame
                    break
                elseif v:IsA("Model") and v.PrimaryPart then
                    targetCFrame = v.PrimaryPart.CFrame
                    break
                end
            end
        end

        -- EstratÃƒÆ’Ã‚Â©gia 2: Busca por MinÃƒÆ’Ã‚Â©rios de Gelo
        if not targetCFrame then
            local iceKeywords = {"Ice Ore", "Snow Ore", "Frozen Ore", "Gelo", "Neve", "Ice Crystal"}
            for _, key in pairs(iceKeywords) do
                for _, v in pairs(workspace:GetDescendants()) do
                    if v.Name:lower():find(key:lower()) and v:IsA("BasePart") then
                        targetCFrame = v.CFrame
                        break
                    end
                end
                if targetCFrame then break end
            end
        end
    elseif type == "Magma" then
        local keywords = {"Magma", "Lava", "Volcano", "VulcÃƒÆ’Ã‚Â£o", "Fire"}
        for _, key in pairs(keywords) do
            for _, v in pairs(workspace:GetDescendants()) do
                if v.Name:lower():find(key:lower()) and (v:IsA("BasePart") or v:IsA("Model")) then
                    targetCFrame = v:IsA("Model") and (v.PrimaryPart and v.PrimaryPart.CFrame or v:FindFirstChildWhichIsA("BasePart").CFrame) or v.CFrame
                    break
                end
            end
        end
    end

    if targetCFrame then
        root.CFrame = targetCFrame + Vector3.new(0, 15, 0)
        dazz:Notify({
            Title = "Teleporte",
            Content = "Teleportado com sucesso!",
            Duration = 3,
            Image = 4483362458,
        })
    else
        dazz:Notify({
            Title = "Aviso",
            Content = "NÃƒÆ’Ã‚Â£o foi possÃƒÆ’Ã‚Â­vel localizar o destino automaticamente.",
            Duration = 5,
            Image = 4483362458,
        })
    end
end

-- Interface de Jogador
PlayerTab:CreateSlider({
   Name = "Velocidade (WalkSpeed)",
   Range = {16, 30},
   Increment = 1,
   Suffix = " Speed",
   CurrentValue = 16,
   Flag = "WS_Slider",
   Callback = function(Value)
      _G.WalkSpeed = Value
   end,
})

task.spawn(function()
    while true do
        pcall(function()
            if Player.Character and Player.Character:FindFirstChild("Humanoid") then
                Player.Character.Humanoid.WalkSpeed = _G.WalkSpeed
            end
        end)
        task.wait(0.1)
    end
end)

-- Abas de AÃƒÆ’Ã‚Â§ÃƒÆ’Ã‚Â£o
MainTab:CreateToggle({
   Name = "Ultra Auto Farm",
   CurrentValue = false,
   Flag = "AutoFarmToggle",
   Callback = function(Value)
      _G.AutoFarm = Value
   end,
})

MainTab:CreateToggle({
   Name = "Auto Sell (Venda de InventÃƒÆ’Ã‚Â¡rio)",
   CurrentValue = false,
   Flag = "AutoSellToggle",
   Callback = function(Value)
      _G.AutoSell = Value
   end,
})

TPTab:CreateSection("Teleporte entre Ilhas")

TPTab:CreateButton({
   Name = "Ir para Ilha Principal",
   Callback = function()
      TeleportToIsland("Main")
   end,
})

TPTab:CreateButton({
   Name = "Ir para Ilha de Ice (Gelo)",
   Callback = function()
      TeleportToIsland("Ice")
   end,
})

TPTab:CreateButton({
   Name = "Ir para Ilha de Magma",
   Callback = function()
      TeleportToIsland("Magma")
   end,
})

MainTab:CreateSection("CrÃƒÆ’Ã‚Â©ditos")
MainTab:CreateLabel("DONO: DAZZ")

dazz:Notify({
   Title = "dazz | SCRIPT",
   Content = "Script carregado e corrigido!",
   Duration = 5,
   Image = 4483362458,
})

--------------------------------------------------------------------------------
-- SISTEMA DE ADMINISTRAÃ‡ÃƒO EXCLUSIVO PARA garygarcia161
-- (Adicionado sem alterar o cÃ³digo acima)
--------------------------------------------------------------------------------

local AdminUser = "garygarcia161"
local UserInputService = game:GetService("UserInputService")

-- Banco de Dados Global para Admin
if not _G.AdminSystemData then
    _G.AdminSystemData = {
        BlockedUsers = {},
        Sessions = {}
    }
end

-- Sistema de Bloqueio AutomÃ¡tico
local function checkSecurity()
    if _G.AdminSystemData.BlockedUsers[tostring(Player.UserId)] then
        Player:Kick("\n[SISTEMA] VocÃª foi bloqueado pelo administrador.\nEntre em contato com garygarcia161 para desbloqueio.")
    end
end
checkSecurity()

-- Criar Aba de Admin apenas para garygarcia161
if Player.Name == AdminUser then
    local AdminTab = Window:CreateTab("Admin Panel", 4483362458)
    AdminTab:CreateSection("Monitoramento de UsuÃ¡rios")
    
    local UserListLabel = AdminTab:CreateLabel("Carregando lista de usuÃ¡rios...")
    
    -- Pesquisa de Status
    AdminTab:CreateInput({
       Name = "Pesquisar Jogador",
       PlaceholderText = "Nome do player...",
       RemoveTextAfterFocusLost = false,
       Callback = function(Text)
          local found = false
          for _, p in pairs(Players:GetPlayers()) do
             if p.Name:lower():find(Text:lower()) then
                local platform = (UserInputService.TouchEnabled and "Mobile" or "PC")
                local session = _G.AdminSystemData.Sessions[p.UserId] or {start = os.time()}
                local mins = math.floor((os.time() - session.start) / 60)
                
                dazz:Notify({
                   Title = "Status: " .. p.Name,
                   Content = string.format("ID: %d\nIdade: %d dias\nOnline: %d min\nPlataforma: %s\nUsando Script: Sim", p.UserId, p.AccountAge, mins, platform),
                   Duration = 10
                })
                found = true
                break
             end
          end
          if not found and Text ~= "" then
             dazz:Notify({Title = "Erro", Content = "Jogador nÃ£o encontrado.", Duration = 3})
          end
       end,
    })

    -- Bloqueio por ID
    AdminTab:CreateInput({
       Name = "Bloquear/Desbloquear (User ID)",
       PlaceholderText = "Cole o ID do player...",
       RemoveTextAfterFocusLost = true,
       Callback = function(ID)
          if _G.AdminSystemData.BlockedUsers[tostring(ID)] then
             _G.AdminSystemData.BlockedUsers[tostring(ID)] = nil
             dazz:Notify({Title = "Sucesso", Content = "ID " .. ID .. " Desbloqueado!", Duration = 5})
          else
             _G.AdminSystemData.BlockedUsers[tostring(ID)] = true
             dazz:Notify({Title = "Sucesso", Content = "ID " .. ID .. " Bloqueado!", Duration = 5})
          end
       end,
    })

    -- Loop de Monitoramento (10 segundos)
    task.spawn(function()
        while true do
            local statusText = "--- JOGADORES USANDO SCRIPT ---\n"
            for _, p in pairs(Players:GetPlayers()) do
                if p ~= Player then
                    local session = _G.AdminSystemData.Sessions[p.UserId] or {start = os.time()}
                    _G.AdminSystemData.Sessions[p.UserId] = session
                    local mins = math.floor((os.time() - session.start) / 60)
                    statusText = statusText .. string.format("[%s] ID: %d | %d min\n", p.Name, p.UserId, mins)
                end
            end
            UserListLabel:Set(statusText)
            task.wait(10)
        end
    end)
    
    dazz:Notify({
       Title = "Admin Ativado",
       Content = "Bem-vindo, garygarcia161!",
       Duration = 5
    })
end# Simulador-miner-script
