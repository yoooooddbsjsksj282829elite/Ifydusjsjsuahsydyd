do
   local r0_rt = true
   if r0_rt then
      for r4_rt, r5_rt in pairs(workspace:GetDescendants()) do
         -- backwards jump barrier
         if r5_rt.ClassName == "Part" or r5_rt.ClassName == "SpawnLocation" or r5_rt.ClassName == "WedgePart" or r5_rt.ClassName == "Terrain" or r5_rt.ClassName == "MeshPart" then
            r5_rt.Material = "Plastic"
            r5_rt.CastShadow = false
         end
      end
      local r1_rt = game
      local r2_rt = r1_rt.Workspace
      local r3_rt = r1_rt:GetService("Lighting")
      local r4_rt = r2_rt:WaitForChild("Terrain")
      local r5_rt = game
      local r6_rt = r5_rt.Workspace
      local r7_rt = r5_rt.Lighting
      local r8_rt = r6_rt.Terrain
      r4_rt.WaterWaveSize = 0
      r4_rt.WaterWaveSpeed = 0
      r4_rt.WaterReflectance = 0
      r4_rt.WaterTransparency = 1
      game.workspace.StreamingEnabled = true
      for r12_rt, r13_rt in ipairs(game.Workspace:GetDescendants()) do
         -- backwards jump barrier
         if r13_rt:IsA("Decal") then
            r13_rt:Destroy()
         end
      end
      settings().Rendering.QualityLevel = "Level01"
      for r12_rt, r13_rt in pairs(r5_rt:GetDescendants()) do
         -- backwards jump barrier
         if r13_rt:IsA("Part") or r13_rt:IsA("Union") or r13_rt:IsA("CornerWedgePart") or r13_rt:IsA("TrussPart") then
            r13_rt.Reflectance = 0
            r13_rt.CastShadow = false
         else
            if r13_rt:IsA("Decal") or r13_rt:IsA("Texture") then
               r13_rt.Transparency = 0
            else
               if r13_rt:IsA("ParticleEmitter") or r13_rt:IsA("Trail") then
                  r13_rt.Lifetime = NumberRange.new(0)
               else
                  if r13_rt:IsA("Explosion") then
                     r13_rt.BlastPressure = 0
                     r13_rt.BlastRadius = 0
                  else
                     if r13_rt:IsA("Fire") or r13_rt:IsA("Smoke") or r13_rt:IsA("Sparkles") then
                        r13_rt.Enabled = false
                     else
                        if r13_rt:IsA("MeshPart") then
                           r13_rt.Reflectance = 0
                           r13_rt.CastShadow = false
                        end
                     end
                  end
               end
            end
         end
         if r13_rt:IsA("Fire") or r13_rt:IsA("ParticleEmitter") then
            r13_rt:Destroy()
            wait()
         end
      end
      for r12_rt, r13_rt in pairs(r7_rt:GetChildren()) do
         -- backwards jump barrier
         if r13_rt:IsA("BlurEffect") or r13_rt:IsA("SunRaysEffect") or r13_rt:IsA("ColorCorrectionEffect") or r13_rt:IsA("BloomEffect") or r13_rt:IsA("DepthOfFieldEffect") then
            r13_rt.Enabled = false
         end
      end
      r7_rt.ShadowSoftness = 0
      r7_rt.GlobalShadows = false
      sethiddenproperty(game.Lighting, "Technology", "Compatibility")
      sethiddenproperty(game:GetService("Lighting"), "Technology", Enum.Technology.Voxel)
      sethiddenproperty(workspace:FindFirstChildOfClass("Terrain"), "Decoration", false)
      workspace:FindFirstChildOfClass("Terrain").WaterWaveSize = 0
      workspace:FindFirstChildOfClass("Terrain").WaterWaveSpeed = 0
      workspace:FindFirstChildOfClass("Terrain").WaterReflectance = 0
      workspace:FindFirstChildOfClass("Terrain").WaterTransparency = 0
   end
   local r1_rt = Instance.new("ScreenGui", game.CoreGui)
   local r2_rt = game.Workspace.CurrentCamera.ViewportSize.X
   local r3_rt = Instance.new("Frame", r1_rt)
   r3_rt.Size = UDim2.new(0.6, 0, 0, 150)
   r3_rt.Position = UDim2.new(0.5, 0, 0.6, 0)
   r3_rt.BackgroundTransparency = 1
   r3_rt.AnchorPoint = Vector2.new(0.5, 0.5)
   r3_rt.ClipsDescendants = true
   r3_rt.ZIndex = 2
   local r4_rt = Instance.new("TextLabel", r3_rt)
   r4_rt.Size = UDim2.new(1, 0, 0.4, 0)
   r4_rt.Position = UDim2.new(0.5, 0, 0.1, 0)
   r4_rt.AnchorPoint = Vector2.new(0.5, 0)
   r4_rt.BackgroundTransparency = 1
   r4_rt.TextColor3 = Color3.fromRGB(0, 0, 0)
   r4_rt.Text = "P"
   r4_rt.Font = Enum.Font.GothamBlack
   r4_rt.TextScaled = true
   r4_rt.TextWrapped = true
   r4_rt.TextStrokeTransparency = 0
   r4_rt.TextStrokeColor3 = Color3.fromRGB(255, 255, 255)
   r4_rt.TextXAlignment = Enum.TextXAlignment.Center
   r4_rt.TextYAlignment = Enum.TextYAlignment.Center
   r4_rt.ZIndex = 3
   local r5_rt = Instance.new("Frame", r3_rt)
   r5_rt.Size = UDim2.new(0.9, 0, 0.01, 0)
   r5_rt.Position = UDim2.new(0.5, 0, 0.55, 0)
   r5_rt.AnchorPoint = Vector2.new(0.5, 0)
   r5_rt.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
   r5_rt.ZIndex = 3
   local r6_rt = Instance.new("TextLabel", r3_rt)
   r6_rt.Size = UDim2.new(1, 0, 0.3, 0)
   r6_rt.Position = UDim2.new(0.5, 0, 0.65, 0)
   r6_rt.AnchorPoint = Vector2.new(0.5, 0)
   r6_rt.BackgroundTransparency = 1
   r6_rt.TextColor3 = Color3.fromRGB(0, 0, 0)
   r6_rt.Text = "discord.gg/n6VhAuyFUq"
   r6_rt.Font = Enum.Font.Gotham
   r6_rt.TextScaled = true
   r6_rt.TextWrapped = true
   r6_rt.TextStrokeTransparency = 0
   r6_rt.TextStrokeColor3 = Color3.fromRGB(255, 255, 255)
   r6_rt.TextXAlignment = Enum.TextXAlignment.Center
   r6_rt.TextYAlignment = Enum.TextYAlignment.Center
   r6_rt.ZIndex = 3
   r3_rt:TweenSizeAndPosition(UDim2.new(0.6, 0, 0, 150), UDim2.new(0.5, 0, 0.6, -75), Enum.EasingDirection.Out, Enum.EasingStyle.Quad, 0.5, true)
   local r7_rt = Instance.new("Sound", game:GetService("SoundService"))
   r7_rt.SoundId = "rbxassetid://9119802009"
   r7_rt.Volume = 6
   r7_rt:Play()
   r7_rt.Ended:Wait()
   delay(7, function() -- proto 42
      r3_rt:TweenSizeAndPosition(UDim2.new(0, 0, 0, 0), UDim2.new(0.5, 0, 0.6, 0), Enum.EasingDirection.In, Enum.EasingStyle.Quad, 0.5, true, function() -- proto 0
         r1_rt:Destroy()
      end)
   end)
   local r8_rt = Instance.new("Sound", game:GetService("SoundService"))
   r8_rt.SoundId = "rbxassetid://9045766377"
   r8_rt.Volume = 3
   r8_rt.Looped = true
   r8_rt:Play()
   delay(10, function() -- proto 5
      r8_rt:Destroy()
   end)
   local r9_rt = Instance.new("ScreenGui")
   local r10_rt = Instance.new("ScreenGui")
   local r11_rt = Instance.new("Frame")
   local r12_rt = Instance.new("ImageLabel")
   local r13_rt = Instance.new("TextLabel")
   local r14_rt = Instance.new("Frame")
   local r15_rt = Instance.new("TextButton")
   local r16_rt = Instance.new("TextButton")
   local r17_rt = Instance.new("TextBox")
   local r18_rt = Instance.new("ScrollingFrame")
   local r19_rt = Instance.new("TextButton")
   local r20_rt = Instance.new("TextButton")
   local r21_rt = Instance.new("TextButton")
   local r22_rt = Instance.new("Frame")
   local r23_rt = Instance.new("TextBox")
   local r24_rt = Instance.new("TextButton")
   local r25_rt = Instance.new("TextButton")
   local r26_rt = Instance.new("Frame")
   local r27_rt = game:GetService("UserInputService")
   local r28_rt = game:GetService("StarterGui")
   local r29_rt = game:GetService("Players")
   local r30_rt = r29_rt.LocalPlayer
   r9_rt.Name = "SettingsGui"
   r9_rt.Parent = game:GetService("CoreGui")
   r11_rt.Parent, r11_rt.Name = r9_rt, "MainFrame"
   r11_rt.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
   r11_rt.Position = UDim2.new(0.5, -150, 0.5, -150)
   r11_rt.Size = UDim2.new(0, 300, 0, 300)
   r11_rt.BorderSizePixel = 2
   r11_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r11_rt.ClipsDescendants = true
   r11_rt.Active = true
   r11_rt.Draggable = true
   r11_rt.Visible = false
   r12_rt.Parent, r12_rt.Name = r11_rt, "BackgroundImage"
   r12_rt.BackgroundTransparency = 1
   r12_rt.Size = UDim2.new(1, 0, 1, 0)
   r12_rt.Image = "rbxassetid://5553946656"
   r12_rt.ImageColor3 = Color3.fromRGB(20, 20, 20)
   r13_rt.Parent, r13_rt.Name = r11_rt, "Title"
   r13_rt.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
   r13_rt.Size = UDim2.new(1, 0, 0, 40)
   r13_rt.Font = Enum.Font.GothamBold
   r13_rt.Text = "Cfgs Menu"
   r13_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r13_rt.TextSize = 24
   r13_rt.TextStrokeTransparency = 0
   r13_rt.BorderSizePixel = 0
   r14_rt.Parent, r14_rt.Name = r11_rt, "RedLine"
   r14_rt.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
   r14_rt.Position = UDim2.new(0, 0, 0, 40)
   r14_rt.Size = UDim2.new(1, 0, 0, 2)
   r14_rt.BorderSizePixel = 0
   r19_rt.Parent, r19_rt.Name = r11_rt, "CloseButton"
   r19_rt.BackgroundTransparency = 1
   r19_rt.Position = UDim2.new(0, 5, 0, 5)
   r19_rt.Size = UDim2.new(0.1, 0, 0.1, 0)
   r19_rt.Text = "X"
   r19_rt.Font = Enum.Font.GothamBold
   r19_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r19_rt.TextSize = 18
   r19_rt.BorderSizePixel = 0
   r17_rt.Parent, r17_rt.Name = r11_rt, "FileNameTextBox"
   r17_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r17_rt.Position = UDim2.new(0.1, 0, 0.15, 0)
   r17_rt.Size = UDim2.new(0.8, 0, 0, 30)
   r17_rt.Font = Enum.Font.Gotham
   r17_rt.PlaceholderText = "Enter file name"
   r17_rt.Text = ""
   r17_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r17_rt.TextSize = 18
   r17_rt.BorderSizePixel = 0
   r18_rt.Parent, r18_rt.Name = r11_rt, "DropDown"
   r18_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r18_rt.Position = UDim2.new(0.1, 0, 0.3, 0)
   r18_rt.Size = UDim2.new(0.8, 0, 0.2, 0)
   r18_rt.Visible = true
   r18_rt.CanvasSize = UDim2.new(0, 0, 0, 0)
   r18_rt.ScrollBarThickness = 8
   r18_rt.BorderSizePixel = 0
   r15_rt.Parent, r15_rt.Name = r11_rt, "SaveButton"
   r15_rt.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
   r15_rt.Position = UDim2.new(0.1, 0, 0.55, 0)
   r15_rt.Size = UDim2.new(0.35, 0, 0, 40)
   r15_rt.Font = Enum.Font.GothamBold
   r15_rt.Text = "Save"
   r15_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r15_rt.TextSize = 18
   r15_rt.BorderSizePixel = 2
   r15_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r16_rt.Parent, r16_rt.Name = r11_rt, "LoadButton"
   r16_rt.BackgroundColor3 = Color3.fromRGB(0, 0, 170)
   r16_rt.Position = UDim2.new(0.55, 0, 0.55, 0)
   r16_rt.Size = UDim2.new(0.35, 0, 0, 40)
   r16_rt.Font = Enum.Font.GothamBold
   r16_rt.Text = "Load"
   r16_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r16_rt.TextSize = 18
   r16_rt.BorderSizePixel = 2
   r16_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r20_rt.Parent, r20_rt.Name = r11_rt, "RenameButton"
   r20_rt.BackgroundColor3 = Color3.fromRGB(170, 170, 0)
   r20_rt.Position = UDim2.new(0.1, 0, 0.7, 0)
   r20_rt.Size = UDim2.new(0.35, 0, 0, 40)
   r20_rt.Font = Enum.Font.GothamBold
   r20_rt.Text = "Rename"
   r20_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r20_rt.TextSize = 18
   r20_rt.BorderSizePixel = 2
   r20_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r21_rt.Parent, r21_rt.Name = r11_rt, "DeleteButton"
   r21_rt.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
   r21_rt.Position = UDim2.new(0.55, 0, 0.7, 0)
   r21_rt.Size = UDim2.new(0.35, 0, 0, 40)
   r21_rt.Font = Enum.Font.GothamBold
   r21_rt.Text = "Delete"
   r21_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r21_rt.TextSize = 18
   r21_rt.BorderSizePixel = 2
   r21_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r10_rt.Name = "FileContentGui"
   r10_rt.Parent = game:GetService("CoreGui")
   r26_rt.Parent, r26_rt.Name = r10_rt, "FileContentDragFrame"
   r26_rt.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
   r26_rt.Position = UDim2.new(0.75, -150, 0.5, -150)
   r26_rt.Size = UDim2.new(0, 300, 0, 30)
   r26_rt.BorderSizePixel = 2
   r26_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r26_rt.Active = true
   r26_rt.Draggable = true
   r25_rt.Parent, r25_rt.Name = r26_rt, "FileContentCloseButton"
   r25_rt.BackgroundTransparency = 1
   r25_rt.Position = UDim2.new(1, -25, 0, 5)
   r25_rt.Size = UDim2.new(0, 20, 0, 20)
   r25_rt.Text = "X"
   r25_rt.Font = Enum.Font.GothamBold
   r25_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r25_rt.TextSize = 18
   r25_rt.BorderSizePixel = 0
   r22_rt.Parent, r22_rt.Name = r26_rt, "FileContentFrame"
   r22_rt.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
   r22_rt.Position = UDim2.new(0, 0, 1, 0)
   r22_rt.Size = UDim2.new(1, 0, 0, 200)
   r22_rt.BorderSizePixel = 2
   r22_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r23_rt.Parent, r23_rt.Name = r22_rt, "FileContentTextBox"
   r23_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r23_rt.Position = UDim2.new(0, 0, 0, 0)
   r23_rt.Size = UDim2.new(1, 0, 0.8, 0)
   r23_rt.Font = Enum.Font.Gotham
   r23_rt.PlaceholderText = "File content will appear here"
   r23_rt.Text = ""
   r23_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r23_rt.TextSize = 14
   r23_rt.BorderSizePixel = 0
   r23_rt.TextYAlignment = Enum.TextYAlignment.Top
   r23_rt.TextWrapped = true
   r23_rt.MultiLine = true
   r23_rt.ClearTextOnFocus = false
   r24_rt.Parent, r24_rt.Name = r22_rt, "SaveContentButton"
   r24_rt.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
   r24_rt.Position = UDim2.new(0, 0, 0.8, 0)
   r24_rt.Size = UDim2.new(1, 0, 0.2, 0)
   r24_rt.Font = Enum.Font.GothamBold
   r24_rt.Text = "Save Cfg"
   r24_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r24_rt.TextSize = 18
   r24_rt.BorderSizePixel = 2
   r24_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r22_rt.Visible = false
   r26_rt.Visible = false
   identifyexploit = function() -- proto 13
      local r0_pr13, r1_pr13 = pcall(identifyexecutor)
      if r0_pr13 then
         return r1_pr13
      end
      local r2_pr13 = (SENTINEL_LOADED and "Sentinel") or (XPROTECT and "SirHurt") or (PROTOSMASHER_LOADED and "Protosmasher") or not FLUXUS_LOADED or "Fluxus"
   end
   local r31_rt = identifyexploit()
   local r32_rt = r31_rt == "Fluxus" and "" or "Pluh_V1"
   local r33_rt = false
   local r34_rt = nil
   local r35_rt = false
   local r36_rt = false
   local r37_rt = function(r0_pr59) -- proto 59
      local r1_pr59 = {
         .PredictionValue = getgenv().PredictionValue,
         .SelectedPart = getgenv().SelectedPart,
         .OrbitRadius = getgenv().OrbitRadius,
         .Orbit = getgenv().Orbit,
         .OrbitSpeed = getgenv().OrbitSpeed,
         .cam = getgenv().cam,
         .AutoPredMath = getgenv().AutoPredMath,
         .Spectate = getgenv().Spectate,
         .Randomizer = getgenv().Randomizer,
         .smoothness = getgenv().smoothness,
         .camwallcheck = getgenv().camwallcheck,
         .look = getgenv().look,
         .AntiGround = getgenv().AntiGroundShots,
         .Enabled = getgenv().Enabled,
         .esp = getgenv().esp,
         .Airshot = getgenv().Airshot,
         .Autopred = getgenv().Autopred,
         .AutoArmorEnabled = getgenv().AutoArmorEnabled,
         .AutoPizzaEnabled = getgenv().AutoPizzaEnabled
      }
      local r2_pr59 = game:GetService("HttpService"):JSONEncode(r1_pr59)
      local r3_pr59 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr59..".pluh_cfg"
      if isfile(r3_pr59) then
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "File already exists!",
            .Duration = 3
         })
         return
      end
      writefile(r3_pr59, r2_pr59)
   end
   local r38_rt = Instance.new("ScreenGui")
   r38_rt.Parent = game.CoreGui
   local r39_rt = Instance.new("TextButton")
   r39_rt.Parent = r38_rt
   r39_rt.Text = "P"
   r39_rt.Size = UDim2.new(0, 40, 0, 40)
   r39_rt.Position = UDim2.new(0, 10, 0.5, -20)
   r39_rt.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
   r39_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r39_rt.Font = Enum.Font.GothamBold
   r39_rt.TextSize = 18
   r39_rt.BorderSizePixel = 0
   r39_rt.Active = true
   r39_rt.Draggable = true
   local r40_rt = Instance.new("UIStroke")
   r40_rt.Color = Color3.fromRGB(255, 255, 255)
   r40_rt.Thickness = 2
   r40_rt.Parent = r39_rt
   r39_rt.Visible = false
   if r32_rt ~= "" and not isfolder(r32_rt) then
      makefolder(r32_rt)
   end
   local r41_rt = function() -- proto 52
      for r3_pr52, r4_pr52 in ipairs(r18_rt:GetChildren()) do
         -- backwards jump barrier
         if r4_pr52:IsA("TextButton") then
            r4_pr52:Destroy()
         end
      end
      local r0_pr52 = listfiles(r32_rt)
      r18_rt.CanvasSize = UDim2.new(0, 0, 0, #r0_pr52 * 30)
      for r4_pr52, r5_pr52 in ipairs(r0_pr52) do
         -- backwards jump barrier
         do
            local r6_pr52 = r5_pr52:match("([^/]+)%.pluh_cfg$")
            if r6_pr52 then
               do
                  local r7_pr52 = Instance.new("TextButton")
                  r7_pr52.Text = r6_pr52
                  r7_pr52.Parent = r18_rt
                  r7_pr52.Size = UDim2.new(1, 0, 0, 30)
                  r7_pr52.Position = UDim2.new(0, 0, 0, r4_pr52 - 1 * 30)
                  r7_pr52.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
                  r7_pr52.Font = Enum.Font.SourceSans
                  r7_pr52.TextColor3 = Color3.fromRGB(255, 255, 255)
                  r7_pr52.TextSize = 18
                  r7_pr52.BorderSizePixel = 0
                  r7_pr52.MouseButton1Click:Connect(function() -- proto 0
                     if r34_rt then
                        r34_rt.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
                     end
                     r7_pr52.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
                     r34_rt = r7_pr52
                     r17_rt.Text = r6_pr52
                     local r0_pr52_0 = r32_rt ~= "" and r32_rt.."/" or ""..r6_pr52..".pluh_cfg"
                     if isfile(r0_pr52_0) then
                        local r1_pr52_0 = readfile(r0_pr52_0)
                        r23_rt.Text = r1_pr52_0
                        r22_rt.Visible = true
                     end
                  end)
               end
               -- explicit close to r7_pr52
            end
         end
         -- explicit close to r6_pr52
      end
   end
   destroyLibraryGui = function() -- proto 29
      if Window and Window.Frame then
         Window.Frame:Destroy()
      end
   end
   r15_rt.MouseButton1Click:Connect(function() -- proto 18
      if r36_rt then
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Cannot save file after closing the GUI!",
            .Duration = 3
         })
         return
      end
      local r0_pr18 = r17_rt.Text
      if r0_pr18 and r0_pr18 ~= "" then
         r37_rt(r0_pr18)
         r41_rt()
         r28_rt:SetCore("SendNotification", {
            .Title = "Success",
            .Text = "Settings saved successfully!",
            .Duration = 3
         })
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Please enter a valid file name!",
            .Duration = 3
         })
      end
   end)
   r20_rt.MouseButton1Click:Connect(function() -- proto 32
      local r0_pr32 = not r34_rt or r34_rt.Text
      local r1_pr32 = r17_rt.Text
      if r0_pr32 and r1_pr32 and r1_pr32 ~= "" then
         local r2_pr32 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr32..".pluh_cfg"
         local r3_pr32 = r32_rt ~= "" and r32_rt.."/" or ""..r1_pr32..".pluh_cfg"
         if isfile(r3_pr32) then
            r28_rt:SetCore("SendNotification", {
               .Title = "Error",
               .Text = "New file name already exists!",
               .Duration = 3
            })
         else
            if isfile(r2_pr32) then
               local r4_pr32 = readfile(r2_pr32)
               writefile(r3_pr32, r4_pr32)
               delfile(r2_pr32)
               r28_rt:SetCore("SendNotification", {
                  .Title = "Success",
                  .Text = "File renamed successfully!",
                  .Duration = 3
               })
               r41_rt()
               r17_rt.Text = ""
               r34_rt = nil
               r22_rt.Visible = false
               r26_rt.Visible = false
            else
               r28_rt:SetCore("SendNotification", {
                  .Title = "Error",
                  .Text = "File to rename does not exist!",
                  .Duration = 3
               })
            end
         end
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Please select a file and enter a valid new file name!",
            .Duration = 3
         })
      end
   end)
   r21_rt.MouseButton1Click:Connect(function() -- proto 58
      local r0_pr58 = not r34_rt or r34_rt.Text
      if r0_pr58 then
         local r1_pr58 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr58..".pluh_cfg"
         if isfile(r1_pr58) then
            delfile(r1_pr58)
            r28_rt:SetCore("SendNotification", {
               .Title = "Success",
               .Text = "File deleted successfully!",
               .Duration = 3
            })
            r34_rt = nil
            r17_rt.Text = ""
            r23_rt.Text = ""
            r22_rt.Visible = false
            r41_rt()
         else
            r28_rt:SetCore("SendNotification", {
               .Title = "Error",
               .Text = "File does not exist!",
               .Duration = 3
            })
         end
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Please select a file to delete!",
            .Duration = 3
         })
      end
   end)
   r19_rt.MouseButton1Click:Connect(function() -- proto 10
      r9_rt.Enabled = false
      r22_rt.Visible = false
      r26_rt.Visible = false
      r39_rt.Visible = true
      r35_rt = true
      r36_rt = true
   end)
   r25_rt.MouseButton1Click:Connect(function() -- proto 40
      r22_rt.Visible = false
      if r34_rt then
         r34_rt.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
      end
      r34_rt = nil
      r17_rt.Text = ""
   end)
   r24_rt.MouseButton1Click:Connect(function() -- proto 26
      if r36_rt then
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Cannot save file after closing the GUI!",
            .Duration = 3
         })
         return
      end
      local r0_pr26 = r17_rt.Text
      local r1_pr26 = r23_rt.Text
      local r2_pr26 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr26..".pluh_cfg"
      if r0_pr26 and r0_pr26 ~= "" then
         if isfile(r2_pr26) then
            writefile(r2_pr26, r1_pr26)
            r28_rt:SetCore("SendNotification", {
               .Title = "Success",
               .Text = "File content saved successfully!",
               .Duration = 3
            })
            r22_rt.Visible = false
            r26_rt.Visible = false
         else
            r28_rt:SetCore("SendNotification", {
               .Title = "Error",
               .Text = "File does not exist!",
               .Duration = 3
            })
         end
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Please enter a valid file name!",
            .Duration = 3
         })
      end
   end)
   r41_rt()
   r30_rt.Chatted:Connect(function(r0_pr53) -- proto 53
      if r0_pr53 == "/e cfg" then
         r9_rt.Enabled = true
         if r11_rt then
            r11_rt.Visible = true
         else
            warn("MainFrame is not defined or not found.")
         end
         r22_rt.Visible = true
         r26_rt.Visible = true
         r36_rt = false
      end
   end)
   getgenv().PredictionValue = 0.163628
   getgenv().SelectedPart = "LowerTorso"
   getgenv().CSelectedPart = "LowerTorso"
   getgenv().cam = getgenv().cam or false
   getgenv().Randomizer = false
   getgenv().AntiGroundShots = false
   getgenv().smoothness = 0.1
   getgenv().Spectate = false
   getgenv().camwallcheck = true
   getgenv().look = false
   getgenv().Enabled = true
   getgenv().esp = true
   getgenv().res = false
   getgenv().Airshot = false
   getgenv().Autopred = false
   local r42_rt = {
      .AutoArmorEnabled = false,
      .AutoPizzaEnabled = false,
      .ARMOR_NAME = "[Medium Armor]",
      .PIZZA_NAME = "[Pizza]",
      ["ALTERNATE_PIZZA_NAME"] = "[Taco]",
      ["NotifyTitle"] = "Autobuying",
      ["NotifyText"] = "Use the GUI button to toggle auto-buying",
      ["NotifyDuration"] = 8,
      ["ArmorShopPath"] = {
         "MAP",
         "Pads",
         "[Medium Armor]"
      },
      ["PizzaShopPath"] = {
         "MAP",
         "Pads",
         "[Pizza]"
      },
      ["AlternatePizzaShopPath"] = {
         "MAP",
         "Pads",
         "[Taco]"
      },
      ["CheckInterval"] = 0,
      ["NotificationDuration"] = 5,
      ["ProximityRadius"] = 10
   }
   getgenv()["Orbit"] = false
   getgenv()["OrbitSpeed"] = 50
   getgenv()["OrbitRadius"] = 10
   getgenv()["AutoPredMath"] = 0.255
   createLibraryGui = function() -- proto 1
      Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/KJ7285/-back-ups-for-libs/0c9ed5c842e4801f30415606bae445e6b7e8e664/cat"))()
      Window = Library:CreateWindow("pluh.lua | @_skidyo.mum | V1", Vector2.new(350, 350), Enum.KeyCode.RightControl)
      Window.Frame.Visible = false
      local r0_pr1 = Window:CreateTab("Main")
      local r1_pr1 = r0_pr1:CreateSector("Silent", "left")
      local r2_pr1 = r0_pr1:CreateSector("Misc", "right")
      local r3_pr1 = r0_pr1:CreateSector("Orbit", "right")
      local r4_pr1 = Window:CreateTab("Auto Buy")
      local r5_pr1 = Window:CreateTab("Others")
      local r6_pr1 = r5_pr1:CreateSector("Other Scripts", "left")
      r3_pr1:AddTextbox("Radius", tostring(getgenv().OrbitRadius), function(r0_pr1_4) -- proto 4
         local r1_pr1_4 = tonumber(r0_pr1_4)
         if r1_pr1_4 then
            getgenv().OrbitRadius = r1_pr1_4
         else
            print("Please enter a valid number for smoothness.")
         end
      end)
      r3_pr1:AddTextbox("Speed", tostring(getgenv().OrbitSpeed), function(r0_pr1_17) -- proto 17
         local r1_pr1_17 = tonumber(r0_pr1_17)
         if Radius then
            getgenv().OrbitSpeed = r1_pr1_17
         else
            print("Please enter a valid number for smoothness.")
         end
      end)
      r3_pr1:AddToggle("Enable Orbit", getgenv().Orbit, function(r0_pr1_7) -- proto 7
         getgenv().Orbit = r0_pr1_7
      end)
      r2_pr1:AddTextbox("Smoothness", tostring(getgenv().smoothness), function(r0_pr1_23) -- proto 23
         local r1_pr1_23 = tonumber(r0_pr1_23)
         if r1_pr1_23 then
            getgenv().smoothness = r1_pr1_23
         else
            print("Please enter a valid number for smoothness.")
         end
      end)
      r2_pr1:AddToggle("Cam", getgenv().cam, function(r0_pr1_5) -- proto 5
         getgenv().cam = r0_pr1_5
      end)
      r2_pr1:AddToggle("Cam wallcheck", getgenv().camwallcheck, function(r0_pr1_19) -- proto 19
         getgenv().camwallcheck = r0_pr1_19
      end)
      r2_pr1:AddToggle("Spectate", getgenv().Spectate, function(r0_pr1_18) -- proto 18
         getgenv().Spectate = r0_pr1_18
      end)
      r2_pr1:AddToggle("Look At", getgenv().look, function(r0_pr1_22) -- proto 22
         getgenv().look = r0_pr1_22
      end)
      r6_pr1:AddButton("Macro", function() -- proto 3
         loadstring(game:HttpGet("https://raw.githubusercontent.com/plah911/whitelister/main/Protected_9901011741398340.txt"))()
      end)
      r6_pr1:AddButton("Fps Boost", function() -- proto 14
         _G.Ignore = {}
         _G.Settings = {
            .Players = {
               ["Ignore Me"] = true,
               ["Ignore Others"] = true,
               ["Ignore Tools"] = true
            },
            .Meshes = {
               .NoMesh = false,
               .NoTexture = false,
               .Destroy = false
            },
            .Images = {
               .Invisible = true,
               .Destroy = false
            },
            .Explosions = {
               .Smaller = true,
               .Invisible = false,
               .Destroy = false
            },
            .Particles = {
               .Invisible = true,
               .Destroy = false
            },
            .TextLabels = {
               .LowerQuality = true,
               .Invisible = false,
               .Destroy = false
            },
            .MeshParts = {
               .LowerQuality = true,
               .Invisible = false,
               .NoTexture = false,
               .NoMesh = false,
               .Destroy = false
            },
            .Other = {
               ["FPS Cap"] = 240,
               ["No Camera Effects"] = true,
               ["No Clothes"] = true,
               ["Low Water Graphics"] = true,
               ["No Shadows"] = true,
               ["Low Rendering"] = true,
               ["Low Quality Parts"] = true,
               ["Low Quality Models"] = true,
               ["Reset Materials"] = true
            }
         }
         loadstring(game:HttpGet("https://raw.githubusercontent.com/CasperFlyModz/discord.gg-rips/main/FPSBooster.lua"))()
      end)
      r1_pr1:AddTextbox("Prediction", tostring(getgenv().PredictionValue), function(r0_pr1_13) -- proto 13
         local r1_pr1_13 = tonumber(r0_pr1_13)
         if r1_pr1_13 then
            getgenv().PredictionValue = r1_pr1_13
         else
            print("Please enter a valid number for prediction.")
         end
      end)
      r1_pr1:AddDropdown("Hit Part", {
         "Head",
         "HumanoidRootPart",
         "UpperTorso",
         "LowerTorso"
      }, getgenv().SelectedPart, false, function(r0_pr1_6) -- proto 6
         getgenv().SelectedPart = r0_pr1_6
      end)
      r1_pr1:AddToggle("Enabled", getgenv().Enabled, function(r0_pr1_8) -- proto 8
         getgenv().Enabled = r0_pr1_8
      end)
      r1_pr1:AddToggle("Randomizer", getgenv().Randomizer, function(r0_pr1_24) -- proto 24
         getgenv().Randomizer = r0_pr1_24
      end)
      r1_pr1:AddToggle("Esp", getgenv().esp, function(r0_pr1_21) -- proto 21
         getgenv().esp = r0_pr1_21
      end)
      r1_pr1:AddToggle("Airshot", getgenv().Airshot, function(r0_pr1_10) -- proto 10
         getgenv().Airshot = r0_pr1_10
      end)
      r1_pr1:AddTextbox("Auto Pred Math", tostring(getgenv().AutoPredMath), function(r0_pr1_11) -- proto 11
         local r1_pr1_11 = tonumber(r0_pr1_11)
         if r1_pr1_11 then
            getgenv().AutoPredMath = r1_pr1_11
         else
            print("Please enter a valid number for smoothness.")
         end
      end)
      r1_pr1:AddToggle("Autopred", getgenv().Autopred, function(r0_pr1_16) -- proto 16
         getgenv().Autopred = r0_pr1_16
      end)
      r1_pr1:AddToggle("AntiGroundShots", getgenv().AntiGroundShots, function(r0_pr1_9) -- proto 9
         getgenv().AntiGroundShots = r0_pr1_9
      end)
      local r7_pr1 = r4_pr1:CreateSector("Guns", "left")
      r7_pr1:AddButton("Armor", function() -- proto 15
         buyItem(r42_rt.ArmorShopPath, nil)
      end)
      r7_pr1:AddButton("Tactical", function() -- proto 1
         buyItem({
            "MAP",
            "Pads",
            "[Tactical Shotgun]"
         }, nil)
      end)
      r7_pr1:AddButton("USP", function() -- proto 2
         buyItem({
            "MAP",
            "Pads",
            "[USP]"
         }, nil)
      end)
      r7_pr1:AddToggle("Auto Armor", false, function(r0_pr1_12) -- proto 12
         getgenv().AutoArmorEnabled = r0_pr1_12
      end)
      local r8_pr1 = r4_pr1:CreateSector("Food", "left")
      r8_pr1:AddButton("Pizza", function() -- proto 0
         local r0_pr1_0 = {
            "MAP",
            "Pads",
            r42_rt.ALTERNATE_PIZZA_NAME
         }
         buyItem(r42_rt.PizzaShopPath, r0_pr1_0)
      end)
      r8_pr1:AddToggle("Auto Pizza", false, function(r0_pr1_20) -- proto 20
         getgenv().AutoPizzaEnabled = r0_pr1_20
      end)
   end
   createLibraryGui()
   local r43_rt = function(r0_pr36) -- proto 36
      if r36_rt then
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Cannot load file after closing the GUI!",
            .Duration = 3
         })
         return
      end
      if r33_rt then
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "A file is already loaded!",
            .Duration = 3
         })
         return
      end
      local r1_pr36 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr36..".pluh_cfg"
      if isfile(r1_pr36) then
         local r2_pr36 = readfile(r1_pr36)
         local r3_pr36 = game:GetService("HttpService"):JSONDecode(r2_pr36)
         getgenv().PredictionValue = r3_pr36.PredictionValue
         getgenv().SelectedPart = r3_pr36.SelectedPart
         getgenv().OrbitRadius = r3_pr36.OrbitRadius
         getgenv().Obrit = r3_pr36.Orbit
         getgenv().OrbitSpeed = r3_pr36.OrbitSpeed
         getgenv().cam = r3_pr36.cam
         getgenv().AutoPredMath = r3_pr36.AutoPredMath
         getgenv().Spectate = r3_pr36.Spectate
         getgenv().Randomizer = r3_pr36.Randomizer
         getgenv().smoothness = r3_pr36.smoothness
         getgenv().camwallcheck = r3_pr36.camwallcheck
         getgenv().look = r3_pr36.look
         getgenv().AntiGroundShots = r3_pr36.AntiGround
         getgenv().Enabled = r3_pr36.Enabled
         getgenv().esp = r3_pr36.esp
         getgenv().Airshot = r3_pr36.Airshot
         getgenv().Autopred = r3_pr36.Autopred
         getgenv().AutoArmorEnabled = r3_pr36.AutoArmorEnabled
         getgenv().AutoPizzaEnabled = r3_pr36.AutoPizzaEnabled
         destroyLibraryGui()
         createLibraryGui()
         r33_rt = true
         r28_rt:SetCore("SendNotification", {
            .Title = "Success",
            .Text = "Settings loaded successfully!",
            .Duration = 3
         })
         r35_rt = true
         r36_rt = true
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "File does not exist!",
            .Duration = 3
         })
      end
   end
   r16_rt.MouseButton1Click:Connect(function() -- proto 56
      local r0_pr56 = r17_rt.Text
      if r0_pr56 and r0_pr56 ~= "" then
         local r1_pr56 = r32_rt ~= "" and r32_rt.."/" or ""..r0_pr56..".pluh_cfg"
         if isfile(r1_pr56) then
            r43_rt(r0_pr56)
            r9_rt.Enabled = false
            r22_rt.Visible = false
            r26_rt.Visible = false
            r39_rt.Visible = true
            r35_rt = true
            r36_rt = true
         else
            r28_rt:SetCore("SendNotification", {
               .Title = "Error",
               .Text = "File does not exist!",
               .Duration = 3
            })
         end
      else
         r28_rt:SetCore("SendNotification", {
            .Title = "Error",
            .Text = "Please enter a valid file name!",
            .Duration = 3
         })
      end
   end)
   announce = function(r0_pr41, r1_pr41, r2_pr41) -- proto 41
      game.StarterGui:SetCore("SendNotification", {
         .Title = r0_pr41,
         .Text = r1_pr41,
         .Duration = r2_pr41
      })
   end
   local r44_rt = game.Players.LocalPlayer
   findShopItem = function(r0_pr57) -- proto 57
      local r1_pr57 = game:GetService("Workspace")
      for r5_pr57, r6_pr57 in ipairs(r0_pr57) do
         -- backwards jump barrier
         r1_pr57 = r1_pr57:FindFirstChild(r6_pr57)
         if not r1_pr57 then
            if r6_pr57 == "Pads" then
               r0_pr57[r5_pr57] = "Shops"
               r1_pr57 = r1_pr57.Parent:FindFirstChild("Shops")
            end
            if not r1_pr57 then
               return nil, r6_pr57
            end
         end
      end
   end
   buyItem = function(r0_pr64, r1_pr64) -- proto 64
      local r2_pr64, r3_pr64 = findShopItem(r0_pr64)
      if not r2_pr64 and r1_pr64 then
         r2_pr64, r3_pr64 = findShopItem(r1_pr64)
      end
      if not r2_pr64 then
         announce("Shop Item Not Found", "Cannot find the path segment: "..r3_pr64, r42_rt.NotificationDuration)
         return
      end
      local r4_pr64 = r2_pr64:FindFirstChild("ClickDetector")
      if not r4_pr64 then
         announce("ClickDetector Not Found", "Cannot find ClickDetector in the shop item part", r42_rt.NotificationDuration)
         return
      end
      fireclickdetector(r4_pr64)
   end
   AutoBuy = function() -- proto 7
      -- backwards jump barrier
      while wait(r42_rt.CheckInterval) do
         if getgenv().AutoArmorEnabled then
            local r0_pr7, r1_pr7 = pcall(buyItem, r42_rt.ArmorShopPath)
            if not r0_pr7 then
               announce("Error", "Failed to execute AutoBuy for Armor: "..r1_pr7, r42_rt.NotificationDuration)
            end
         end
         if getgenv().AutoPizzaEnabled then
            local r0_pr7, r1_pr7 = pcall(buyItem, r42_rt.PizzaShopPath, r42_rt.AlternatePizzaShopPath)
            if not r0_pr7 then
               announce("Error", "Failed to execute AutoBuy for Pizza: "..r1_pr7, r42_rt.NotificationDuration)
            end
         end
      end
   end
   coroutine["wrap"](AutoBuy)()
   local r45_rt = Instance.new("ScreenGui")
   local r46_rt = Instance.new("Frame")
   local r47_rt = Instance.new("TextBox")
   local r48_rt = Instance.new("TextButton")
   local r49_rt = Instance.new("TextButton")
   r45_rt.Name = "ChoiceGui"
   r45_rt.Parent = game:GetService("CoreGui")
   r45_rt.Enabled = true
   r46_rt.Parent, r46_rt.Name = r45_rt, "ChoiceFrame"
   r46_rt.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
   r46_rt.Position = UDim2.new(0.5, -150, 0.5, -100)
   r46_rt.Size = UDim2.new(0, 300, 0, 200)
   r46_rt.BorderSizePixel = 2
   r46_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r46_rt.Active = true
   r46_rt.Draggable = true
   r47_rt.Parent, r47_rt.Name = r46_rt, "ChoiceTextBox"
   r47_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r47_rt.Position = UDim2.new(0.1, 0, 0.1, 0)
   r47_rt.Size = UDim2.new(0.8, 0, 0.5, 0)
   r47_rt.Font = Enum.Font.Gotham
   r47_rt.Text = "Click Continue if you don't have sets, click Open Cfg to load cfgs, or just click the X in the cfg gui to continue"
   r47_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r47_rt.TextSize = 18
   r47_rt.TextWrapped = true
   r47_rt.TextYAlignment = Enum.TextYAlignment.Top
   r47_rt.ClearTextOnFocus = false
   r48_rt.Parent, r48_rt.Name = r46_rt, "ContinueButton"
   r48_rt.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
   r48_rt.Position = UDim2.new(0.1, 0, 0.7, 0)
   r48_rt.Size = UDim2.new(0.35, 0, 0.2, 0)
   r48_rt.Font = Enum.Font.GothamBold
   r48_rt.Text = "Continue"
   r48_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r48_rt.TextSize = 18
   r48_rt.BorderSizePixel = 2
   r48_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r49_rt.Name = "OpenCfgsButton"
   r49_rt.Parent = r46_rt
   r49_rt.BackgroundColor3 = Color3.fromRGB(0, 0, 170)
   r49_rt.Position = UDim2.new(0.55, 0, 0.7, 0)
   r49_rt.Size = UDim2.new(0.35, 0, 0.2, 0)
   r49_rt.Font = Enum.Font.GothamBold
   r49_rt.Text = "Open Cfgs"
   r49_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r49_rt.TextSize = 18
   r49_rt.BorderSizePixel = 2
   r49_rt.BorderColor3 = Color3.fromRGB(0, 0, 0)
   r48_rt.MouseButton1Click:Connect(function() -- proto 16
      r45_rt.Enabled = false
      Window.Frame.Visible = true
      r39_rt.Visible = true
   end)
   r49_rt.MouseButton1Click:Connect(function() -- proto 50
      r45_rt.Enabled = false
      r9_rt.Enabled = true
      if r11_rt then
         r11_rt.Visible = true
      else
         warn("MainFrame is not defined or not found.")
      end
      r22_rt.Visible = true
      r26_rt.Visible = true
      r36_rt = false
   end)
   r39_rt.MouseButton1Click:Connect(function() -- proto 51
      if Window.Frame.Visible then
         Window.Frame.Visible = false
      else
         Window.Frame.Visible = true
      end
   end)
   -- backwards jump barrier
   while r45_rt.Enabled do
      task.wait(0.1)
   end
   local r50_rt = function(r0_pr54, r1_pr54) -- proto 54
      game:GetService("StarterGui"):SetCore("SendNotification", {
         .Title = r0_pr54,
         .Text = r1_pr54,
         .Icon = "rbxassetid://6675147486",
         .Duration = 2.5
      })
   end
   r50_rt("Loading", "Loading Settings...")
   wait(1)
   local r51_rt = true
   local r52_rt = 0
   local r53_rt = 50
   local r54_rt = game:GetService("Workspace").CurrentCamera
   local r55_rt = nil
   local r56_rt = false
   local r57_rt = 0.1276217616
   local r58_rt = game.Players.LocalPlayer:GetMouse()
   r50_rt("Loading", "Initializing Auto Air Shot GUI...")
   wait(1)
   local r59_rt = function(r0_pr35) -- proto 35
      local r1_pr35 = r0_pr35.Character.HumanoidRootPart.Velocity
      if not r1_pr35 then
         return false
      end
      if r1_pr35.Y < -70 then
         return true
      end
      if 450 < r1_pr35.X or r1_pr35.X < -35 then
         return true
      end
      if 60 < r1_pr35.Y then
         return true
      end
      if 35 < r1_pr35.Z or r1_pr35.Z < -35 then
         return true
      end
      local r2_pr35 = false
   end
   local r60_rt = false
   local r61_rt = nil
   local r62_rt = Instance.new("ScreenGui")
   r62_rt.Parent = game.CoreGui
   local r63_rt = Instance.new("Frame")
   r63_rt.Size = UDim2.new(0, 80, 0, 40)
   r63_rt.Position = UDim2.new(0.5, -40, 0.5, -20)
   r63_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r63_rt.BorderSizePixel = 0
   r63_rt.Parent = r62_rt
   r63_rt.Active = true
   r63_rt.Draggable = true
   local r64_rt = Instance.new("UICorner")
   r64_rt["CornerRadius"] = UDim.new(0, 10)
   r64_rt.Parent = r63_rt
   local r65_rt = Instance.new("TextButton")
   r65_rt.Size = UDim2.new(0, 60, 0, 20)
   r65_rt.Position = UDim2.new(0.5, -30, 0.5, -10)
   r65_rt.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
   r65_rt.Text = "Air // Off"
   r65_rt.Font = Enum.Font.GothamBold
   r65_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r65_rt.TextSize = 12
   r65_rt.Parent = r63_rt
   local r66_rt = Instance.new("UICorner")
   r66_rt["CornerRadius"] = UDim.new(0, 6)
   r66_rt.Parent = r65_rt
   local r67_rt = function() -- proto 47
      local r0_pr47 = Enum.HumanoidStateType.GettingUp
      local r1_pr47 = false
      r61_rt = game:GetService("RunService").Heartbeat:Connect(function() -- proto 0
         if AutoShootState and r55_rt then
            do
               local r0_pr47_0 = not game.Players.LocalPlayer.Character or game.Players.LocalPlayer.Character:FindFirstChildWhichIsA("Tool")
               if r0_pr47_0 then
                  local r1_pr47_0 = not r55_rt.Character or r55_rt.Character:FindFirstChild("HumanoidRootPart")
                  local r2_pr47_0 = not r55_rt.Character or r55_rt.Character:FindFirstChild("Humanoid")
                  if r1_pr47_0 and r2_pr47_0 then
                     local r3_pr47_0 = r2_pr47_0:GetState()
                     if (r3_pr47_0 == Enum.HumanoidStateType.Freefall or r3_pr47_0 == Enum.HumanoidStateType.Jumping) and r3_pr47_0 ~= r0_pr47 then
                        r1_pr47 = true
                        task.delay(0.2, function() -- proto 0
                           if r1_pr47 then
                              r0_pr47_0:Activate()
                              task.delay(0.35, function() -- proto 0
                                 r1_pr47 = false
                              end)
                           end
                        end)
                     end
                     r0_pr47 = r3_pr47_0
                  end
               end
            end
            -- explicit close to r0_pr47_0
         end
      end)
   end
   local r68_rt = function() -- proto 12
      r60_rt = not r60_rt
      AutoShootState = r60_rt
      if r60_rt then
         r65_rt.Text = "Air // On"
         r67_rt()
      else
         r65_rt.Text = "Air // Off"
         if r61_rt then
            r61_rt:Disconnect()
            r61_rt = nil
         end
      end
   end
   r65_rt.MouseButton1Click:Connect(r68_rt)
   r50_rt("Loading", "Loading GUI Components...")
   wait(1)
   local r69_rt = Instance.new("ScreenGui")
   local r70_rt = Instance.new("Frame")
   local r71_rt = Instance.new("UICorner")
   local r72_rt = Instance.new("TextButton")
   local r73_rt = Instance.new("UICorner")
   local r74_rt = Instance.new("UIStroke")
   r69_rt.Name = "Pluh"
   r69_rt.Parent = game.CoreGui
   r69_rt["ZIndexBehavior"] = Enum["ZIndexBehavior"]["Sibling"]
   r70_rt.Parent = r69_rt
   r70_rt.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
   r70_rt.BackgroundTransparency = 0.15
   r70_rt.BorderColor3 = Color3.fromRGB(70, 70, 70)
   r70_rt.BorderSizePixel = 2
   r70_rt.Position = UDim2.new(0.133798108, 0, 0.20107238, 0)
   r70_rt.Size = UDim2.new(0, 202, 0, 70)
   r70_rt.Active = true
   r70_rt.Draggable = true
   local r75_rt = function() -- proto 21
      r70_rt.Position = UDim2.new(0.5, -r70_rt.AbsoluteSize.X / 2, 0, -r70_rt.AbsoluteSize.Y / 2)
   end
   r75_rt()
   r70_rt:GetPropertyChangedSignal("AbsoluteSize"):Connect(r75_rt)
   r71_rt["CornerRadius"] = UDim.new(0, 15)
   r74_rt.Parent, r71_rt.Parent = r70_rt, r70_rt
   r74_rt.Thickness = 3
   r74_rt.Transparency = 0.5
   r72_rt.Parent, r74_rt.Color = r70_rt, Color3.fromRGB(100, 100, 100)
   r72_rt.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
   r72_rt.BorderSizePixel = 0
   r72_rt.BackgroundTransparency = 0.3
   r72_rt.Position = UDim2.new(0.5, 0, 0.5, 0)
   r72_rt.AnchorPoint = Vector2.new(0.5, 0.5)
   r72_rt.Size = UDim2.new(0, 180, 0, 44)
   r72_rt.Font = Enum.Font["Cartoon"]
   r72_rt.Text = "Pluh V1"
   r72_rt.TextColor3 = Color3.fromRGB(255, 255, 255)
   r72_rt.TextScaled = true
   r72_rt.TextSize = 18
   r72_rt.TextWrapped = true
   r73_rt["CornerRadius"] = UDim.new(0, 15)
   r73_rt.Parent = r72_rt
   local r76_rt = false
   local r77_rt = game:GetService("RunService")
   r50_rt("Loading", "Initializing Main Functionality...")
   wait(1)
   local r78_rt = game:GetService("Players")
   local r79_rt = game:GetService("RunService")
   local r80_rt = game:GetService("Lighting")
   local r81_rt = r78_rt.LocalPlayer
   local r82_rt = r81_rt:GetMouse()
   local r83_rt = workspace.CurrentCamera
   local r84_rt = Instance.new("ColorCorrectionEffect", r80_rt)
   local r85_rt = Instance.new("BlurEffect", r80_rt)
   local r86_rt = Instance.new("SunRaysEffect", r80_rt)
   r85_rt.Size = 0
   r86_rt["Intensity"] = 0
   local r87_rt = Drawing.new
   local r88_rt = Color3.fromRGB
   local r89_rt = Vector3.new
   local r90_rt = Vector2.new
   local r91_rt = math["floor"]
   local r92_rt = math["ceil"]
   local r93_rt = {
      ["players"] = {},
      ["enabled"] = false,
      ["fontsize"] = 16,
      ["font"] = 0,
      .settings = {
         ["name"] = {
            ["enabled"] = true,
            ["outline"] = true,
            ["color"] = r88_rt(255, 255, 255),
            ["outlineColor"] = r88_rt(255, 0, 0)
         },
         ["box"] = {
            ["enabled"] = true,
            ["outline"] = true,
            ["color"] = r88_rt(255, 255, 255),
            ["outlineColor"] = r88_rt(255, 0, 0)
         },
         ["healthbar"] = {
            ["enabled"] = true,
            ["outline"] = true,
            ["color"] = r88_rt(255, 255, 255),
            ["outlineColor"] = r88_rt(0, 0, 0)
         },
         ["healthtext"] = {
            ["enabled"] = true,
            ["outline"] = true,
            ["color"] = r88_rt(255, 255, 255),
            ["outlineColor"] = r88_rt(255, 0, 0)
         },
         ["distance"] = {
            ["enabled"] = true,
            ["outline"] = true,
            ["color"] = r88_rt(255, 255, 255),
            ["outlineColor"] = r88_rt(255, 0, 0)
         }
      }
   }
   r93_rt["NewDrawing"] = function(r0_pr19, r1_pr19) -- proto 19
      local r2_pr19 = r87_rt(r0_pr19)
      for r6_pr19, r7_pr19 in next, r1_pr19 or {}, nil do
         -- backwards jump barrier
         r2_pr19[r6_pr19] = r7_pr19
      end
   end
   r93_rt["NewPlayer"] = function(r0_pr65) -- proto 65
      r93_rt.players[r0_pr65] = {
         .name = r93_rt.NewDrawing("Text", {
            .Color = r88_rt(255, 255, 255),
            .Outline = true,
            .Center = true,
            .Size = 13,
            .Font = 0
         }),
         .boxOutline = r93_rt.NewDrawing("Square", {
            .Color = r88_rt(255, 0, 0),
            .Thickness = 3,
            .Filled = false
         }),
         .box = r93_rt.NewDrawing("Square", {
            .Color = r88_rt(255, 255, 255),
            .Thickness = 1,
            .Transparency = 1,
            .Filled = false
         }),
         .healthBarOutline = r93_rt.NewDrawing("Line", {
            .Color = r88_rt(0, 0, 0),
            .Thickness = 3
         }),
         .healthBar = r93_rt.NewDrawing("Line", {
            .Color = r88_rt(255, 255, 255),
            .Thickness = 1
         }),
         .healthText = r93_rt.NewDrawing("Text", {
            .Color = r88_rt(255, 255, 255),
            .Outline = true,
            .Center = true,
            .Size = 13,
            .Font = 0
         }),
         .distance = r93_rt.NewDrawing("Text", {
            .Color = r88_rt(255, 255, 255),
            .Outline = true,
            .Center = true,
            .Size = 13,
            .Font = 0
         })
      }
   end
   identifyexploit = function() -- proto 22
      local r0_pr22, r1_pr22 = pcall(identifyexecutor)
      if r0_pr22 then
         return r1_pr22
      end
      local r2_pr22 = (SENTINEL_LOADED and "Sentinel") or (XPROTECT and "SirHurt") or (PROTOSMASHER_LOADED and "Protosmasher") or not FLUXUS_LOADED or "Fluxus"
   end
   enableHighlightESP = function(r0_pr38) -- proto 38
      if r0_pr38 and getgenv().esp and r0_pr38.Character then
         local r1_pr38 = Instance.new("Highlight")
         r1_pr38.FillColor = Color3.fromRGB(255, 0, 0)
         r1_pr38.OutlineColor = Color3.fromRGB(255, 255, 255)
         r1_pr38.FillTransparency = 0.5
         r1_pr38.OutlineTransparency = 0
         r1_pr38.Parent = r0_pr38.Character
         local r2_pr38 = Instance.new("BillboardGui")
         r2_pr38.Name = "DisplayNameESP"
         r2_pr38.Adornee = r0_pr38.Character:WaitForChild("HumanoidRootPart")
         r2_pr38.Size = UDim2.new(0, 200, 0, 50)
         r2_pr38.StudsOffset = Vector3.new(0, 3, 0)
         r2_pr38.AlwaysOnTop = true
         r2_pr38.Parent = r0_pr38.Character
         local r3_pr38 = Instance.new("TextLabel")
         r3_pr38.Size = UDim2.new(1, 0, 1, 0)
         r3_pr38.BackgroundTransparency = 1
         r3_pr38.TextColor3 = Color3.fromRGB(255, 255, 255)
         r3_pr38.TextStrokeTransparency = 0.5
         r3_pr38.Text = r0_pr38.DisplayName
         r3_pr38.Font = Enum.Font.SourceSansBold
         r3_pr38.TextSize = 20
         r3_pr38.Parent = r2_pr38
      end
   end
   removeHighlightESP = function(r0_pr39) -- proto 39
      if r0_pr39 and r0_pr39.Character then
         local r1_pr39 = r0_pr39.Character:FindFirstChildOfClass("Highlight")
         if r1_pr39 then
            r1_pr39:Destroy()
         end
         local r2_pr39 = r0_pr39.Character:FindFirstChild("DisplayNameESP")
         if r2_pr39 then
            r2_pr39:Destroy()
         end
      end
   end
   onPlayerDied = function(r0_pr49) -- proto 49
      if r31_rt == "Fluxus" then
         r0_pr49.CharacterAdded:Connect(function(r0_pr49_0) -- proto 0
            if getgenv().esp then
               enableHighlightESP(r0_pr49)
            end
         end)
      end
   end
   local r94_rt = identifyexploit()
   r72_rt.MouseButton1Click:Connect(function() -- proto 14
      Locking = not Locking
      if Locking then
         r56_rt = true
         r55_rt = getClosestPlayerToCursor()
         if r55_rt then
            r50_rt(";Pluh V1:", " "..tostring(r55_rt.Character.Humanoid.DisplayName))
            if r94_rt == "Fluxus" then
               enableHighlightESP(r55_rt)
               r55_rt.Character:FindFirstChildOfClass("Humanoid").Died:Connect(function() -- proto 0
                  onPlayerDied(r55_rt)
               end)
            else
               r93_rt.NewPlayer(r55_rt)
               r93_rt.enabled = true
            end
         end
      else
         r56_rt = false
         if r94_rt ~= "Fluxus" then
            r93_rt.enabled = false
            for r3_pr14, r4_pr14 in pairs(r93_rt.players) do
               -- backwards jump barrier
               r4_pr14.name.Visible = false
               r4_pr14.boxOutline.Visible = false
               r4_pr14.box.Visible = false
               r4_pr14.healthBarOutline.Visible = false
               r4_pr14.healthBar.Visible = false
               r4_pr14.healthText.Visible = false
               r4_pr14.distance.Visible = false
            end
         else
            if r55_rt then
               removeHighlightESP(r55_rt)
            end
         end
         r55_rt = nil
         if shadeConnection then
            shadeConnection:Disconnect()
         end
         r74_rt.Color = Color3.fromRGB(100, 100, 100)
      end
      if r55_rt then
         if shadeConnection then
            shadeConnection:Disconnect()
         end
         shadeConnection = game:GetService("RunService").RenderStepped:Connect(function() -- proto 1
            local r0_pr14_1 = tick() % 3
            local r1_pr14_1 = math.abs(math.sin(r0_pr14_1 * math.pi / 1.5)) * 100
            r74_rt.Color = Color3.fromRGB(r1_pr14_1, r1_pr14_1, r1_pr14_1)
            if not r55_rt then
               shadeConnection:Disconnect()
               r74_rt.Color = Color3.fromRGB(100, 100, 100)
            end
         end)
      else
         r74_rt.Color = Color3.fromRGB(100, 100, 100)
      end
   end)
   local r95_rt = 5
   local r96_rt = false
   local r97_rt = function() -- proto 3
      local r0_pr3 = game.Players.LocalPlayer
      if r0_pr3 and r0_pr3.Character and r0_pr3.Character:FindFirstChild("Humanoid") then
         r0_pr3.Character.Humanoid.Health = 0
      end
   end
   local r98_rt = function(r0_pr23, r1_pr23, r2_pr23, r3_pr23) -- proto 23
      local r4_pr23 = tick() * r2_pr23
      local r5_pr23 = math.cos(r4_pr23) * r1_pr23
      local r6_pr23 = math.sin(r4_pr23) * r1_pr23
      local r7_pr23 = r0_pr23.Position
      local r8_pr23 = Vector3.new(r7_pr23.X + r5_pr23, r7_pr23.Y + r3_pr23, r7_pr23.Z + r6_pr23)
      local r9_pr23 = game.Players.LocalPlayer.Character
      if r9_pr23 and r9_pr23.PrimaryPart then
         local r10_pr23 = r9_pr23.PrimaryPart.CFrame - r9_pr23.PrimaryPart.Position
         r9_pr23:SetPrimaryPartCFrame(CFrame.new(r8_pr23) * r10_pr23)
      end
   end
   local r99_rt = false
   game:GetService("RunService")["RenderStepped"]:Connect(function() -- proto 2
      if not r96_rt then
         r97_rt()
         r96_rt = true
         return
      end
      if getgenv().Orbit and r55_rt and r55_rt.Character and r55_rt.Character:FindFirstChild("HumanoidRootPart") then
         if not r99_rt then
            workspace.CurrentCamera.CameraSubject = r55_rt.Character.Humanoid
            r99_rt = true
         end
         local r0_pr2 = r55_rt.Character:FindFirstChild("Humanoid")
         if r0_pr2 then
            local r1_pr2 = r0_pr2:GetState()
            r95_rt = (r1_pr2 == Enum.HumanoidStateType.Jumping or r1_pr2 == Enum.HumanoidStateType.Freefall) and 5 or 5
         end
         r98_rt(r55_rt.Character.HumanoidRootPart, getgenv().OrbitRadius, getgenv().OrbitSpeed, r95_rt)
      else
         if r99_rt then
            local r0_pr2 = game.Players.LocalPlayer
            if r0_pr2.Character and r0_pr2.Character:FindFirstChild("Humanoid") then
               workspace.CurrentCamera.CameraSubject = r0_pr2.Character.Humanoid
            end
            r99_rt = false
         end
      end
   end)
   r79_rt["Heartbeat"]:Connect(function() -- proto 24
      if getgenv().Orbit == true and r55_rt then
         local r0_pr24 = r81_rt.Character:FindFirstChildWhichIsA("Tool")
         if r0_pr24 then
            r0_pr24:Activate()
         end
      end
   end)
   spawn(function() -- proto 55
      while true do
         -- backwards jump barrier
         while not r55_rt or not r55_rt.Character or not r55_rt.Character:FindFirstChild("Humanoid") do
            wait()
         end
         if getgenv().Spectate == true then
            workspace.CurrentCamera.CameraSubject = r55_rt.Character.Humanoid
         end
         -- backwards jump barrier
         while r55_rt and getgenv().Spectate do
            if not r55_rt or not r55_rt.Character or not r55_rt.Character:FindFirstChild("Humanoid") then
               workspace.CurrentCamera.CameraSubject = r81_rt.Character.Humanoid
               break
            end
            wait()
         end
         workspace.CurrentCamera.CameraSubject = r81_rt.Character.Humanoid
         wait()
      end
   end)
   local r100_rt = function(r0_pr8) -- proto 8
      local r1_pr8 = not r0_pr8.Character or r0_pr8.Character:FindFirstChild("HumanoidRootPart")
      if not r1_pr8 then
         return Vector3.new(0, 0, 0)
      end
      local r2_pr8 = r1_pr8.Position
      wait(0.145)
      if not r0_pr8.Character or not r0_pr8.Character:FindFirstChild("HumanoidRootPart") then
         return Vector3.new(0, 0, 0)
      end
      local r3_pr8 = r1_pr8.Position
      local r4_pr8 = r3_pr8 - r2_pr8 / 0.145
   end
   local r101_rt = nil
   game:GetService("RunService")["Heartbeat"]:Connect(function(r0_pr0) -- proto 0
      if r55_rt and r55_rt.Character and r55_rt.Character:FindFirstChild("HumanoidRootPart") then
         local r1_pr0 = r55_rt.Character:FindFirstChild("HumanoidRootPart")
         r1_pr0.CanCollide = false
         r101_rt = r100_rt(r55_rt)
      end
   end)
   local r102_rt = game:GetService("RunService")
   local r103_rt = game:GetService("Players")
   local r104_rt = function(r0_pr62) -- proto 62
      task.defer(function() -- proto 0
         if r0_pr62 and r0_pr62.Character and r0_pr62.Character:FindFirstChild("HumanoidRootPart") then
            local r0_pr62_0 = r0_pr62.Character.HumanoidRootPart
            local r1_pr62_0 = r0_pr62_0.Position + Vector3.new(0, 5, 0)
            r0_pr62_0.Position = r0_pr62_0.Position:Lerp(r1_pr62_0, 0.1)
         end
      end)
   end
   local r105_rt = function(r0_pr20) -- proto 20
      if r0_pr20 and r0_pr20.Character then
         local r1_pr20 = r0_pr20.Character:FindFirstChild("Humanoid")
         if r1_pr20 then
            r1_pr20.StateChanged:Connect(function(r0_pr20_0, r1_pr20_0) -- proto 0
               if r1_pr20_0 == Enum.HumanoidStateType.Freefall then
                  r104_rt(r0_pr20)
               end
            end)
         end
      end
   end
   local r106_rt = r103_rt.LocalPlayer
   r105_rt(r106_rt)
   r105_rt(r55_rt)
   if r55_rt and getgenv().AntiGroundShots then
      r102_rt["Stepped"]:Connect(function() -- proto 27
         if r55_rt.Character and r55_rt.Character:FindFirstChild("Humanoid") and r55_rt.Character.Humanoid:GetState() == Enum.HumanoidStateType.Freefall then
            local r0_pr27 = r55_rt.Character.HumanoidRootPart.Velocity
            r55_rt.Character.HumanoidRootPart.Velocity = Vector3.new(r0_pr27.X, r0_pr27.Y / 5, r0_pr27.Z)
         end
      end)
   end
   r102_rt["RenderStepped"]:Connect(function() -- proto 15
      if not r93_rt.enabled or not r55_rt or not getgenv().esp then
         return
      end
      local r0_pr15 = r55_rt.Character
      if not r0_pr15 then
         return
      end
      local r1_pr15 = r0_pr15:FindFirstChild("Humanoid")
      local r2_pr15 = r0_pr15:FindFirstChild("HumanoidRootPart")
      local r3_pr15 = r0_pr15:FindFirstChild("Head")
      if r1_pr15 and r2_pr15 and r3_pr15 then
         local r4_pr15 = r93_rt.players[r55_rt]
         if not r4_pr15 then
            r93_rt.NewPlayer(r55_rt)
            r4_pr15 = r93_rt.players[r55_rt]
         end
         local r5_pr15, r6_pr15 = r83_rt:WorldToViewportPoint(r2_pr15.Position)
         local r7_pr15 = r83_rt:WorldToViewportPoint(r2_pr15.Position - Vector3.new(0, 3, 0)).Y - r83_rt:WorldToViewportPoint(r2_pr15.Position + Vector3.new(0, 2.6, 0)).Y / 2
         local r8_pr15 = Vector2.new(math.floor(r7_pr15 * 1.5), math.floor(r7_pr15 * 1.9))
         local r9_pr15 = Vector2.new(math.floor(r5_pr15.X - r7_pr15 * 1.5 / 2), math.floor(r5_pr15.Y - r7_pr15 * 1.6 / 2))
         local r10_pr15 = r8_pr15.Y + r9_pr15.Y + 1
         if r6_pr15 and r93_rt.enabled then
            if r93_rt.settings.name.enabled then
               r4_pr15.name.Position = Vector2.new(r8_pr15.X / 2 + r9_pr15.X, r9_pr15.Y - 16)
               r4_pr15.name.Outline = r93_rt.settings.name.outline
               r4_pr15.name.Text = tostring(r55_rt.Name)
               r4_pr15.name.Color = r93_rt.settings.name.color
               r4_pr15.name.OutlineColor = r93_rt.settings.name.outlineColor
               r4_pr15.name.Font = r93_rt.font
               r4_pr15.name.Size = r93_rt.fontsize
               r4_pr15.name.Visible = true
            else
               r4_pr15.name.Visible = false
            end
            if r93_rt.settings.distance.enabled and r106_rt.Character and r106_rt.Character:FindFirstChild("HumanoidRootPart") then
               r4_pr15.distance.Position = Vector2.new(r8_pr15.X / 2 + r9_pr15.X, r10_pr15)
               r4_pr15.distance.Outline = r93_rt.settings.distance.outline
               r4_pr15.distance.Text = "["..math.floor(r2_pr15.Position - r106_rt.Character.HumanoidRootPart.Position.Magnitude).."m]"
               r4_pr15.distance.Color = r93_rt.settings.distance.color
               r4_pr15.distance.OutlineColor = r93_rt.settings.distance.outlineColor
               r10_pr15 = r10_pr15 + 15
               r4_pr15.distance.Font = r93_rt.font
               r4_pr15.distance.Size = r93_rt.fontsize
               r4_pr15.distance.Visible = true
            else
               r4_pr15.distance.Visible = false
            end
            if r93_rt.settings.box.enabled then
               r4_pr15.boxOutline.Size = r8_pr15
               r4_pr15.boxOutline.Position = r9_pr15
               r4_pr15.boxOutline.Visible = r93_rt.settings.box.outline
               r4_pr15.boxOutline.Color = r93_rt.settings.box.outlineColor
               r4_pr15.box.Size = r8_pr15
               r4_pr15.box.Position = r9_pr15
               r4_pr15.box.Color = Color3.fromRGB(45, 45, 45)
               r4_pr15.box.Transparency = 1
               r4_pr15.box.Filled = false
               r4_pr15.box.Visible = true
            else
               r4_pr15.boxOutline.Visible = false
               r4_pr15.box.Visible = false
            end
            if r93_rt.settings.healthbar.enabled then
               r4_pr15.healthBar.From = Vector2.new(r9_pr15.X - 5, r9_pr15.Y + r8_pr15.Y)
               r4_pr15.healthBar.To = Vector2.new(r4_pr15.healthBar.From.X, r4_pr15.healthBar.From.Y - r1_pr15.Health / r1_pr15.MaxHealth * r8_pr15.Y)
               r4_pr15.healthBar.Color = r93_rt.settings.healthbar.color
               r4_pr15.healthBar.Visible = true
               r4_pr15.healthBarOutline.From = Vector2.new(r4_pr15.healthBar.From.X, r9_pr15.Y + r8_pr15.Y + 1)
               r4_pr15.healthBarOutline.To = Vector2.new(r4_pr15.healthBar.From.X, r4_pr15.healthBar.From.Y - 1 * r8_pr15.Y - 1)
               r4_pr15.healthBarOutline.Color = r93_rt.settings.healthbar.outlineColor
               r4_pr15.healthBarOutline.Visible = r93_rt.settings.healthbar.outline
            else
               r4_pr15.healthBarOutline.Visible = false
               r4_pr15.healthBar.Visible = false
            end
            if r93_rt.settings.healthtext.enabled then
               r4_pr15.healthText.Text = tostring(math.floor(r1_pr15.Health / r1_pr15.MaxHealth * 100 + 0.5))
               r4_pr15.healthText.Position = Vector2.new(r9_pr15.X - 20, r9_pr15.Y + r8_pr15.Y - 1 * r8_pr15.Y - 1)
               r4_pr15.healthText.Color = r93_rt.settings.healthtext.color
               r4_pr15.healthText.OutlineColor = r93_rt.settings.healthtext.outlineColor
               r4_pr15.healthText.Outline = r93_rt.settings.healthtext.outline
               r4_pr15.healthText.Font = r93_rt.font
               r4_pr15.healthText.Size = r93_rt.fontsize
               r4_pr15.healthText.Visible = true
               break
            end
            r4_pr15.healthText.Visible = false
            break
         end
         r4_pr15.name.Visible = false
         r4_pr15.boxOutline.Visible = false
         r4_pr15.box.Visible = false
         r4_pr15.healthBarOutline.Visible = false
         r4_pr15.healthBar.Visible = false
         r4_pr15.healthText.Visible = false
         r4_pr15.distance.Visible = false
         break
      end
      for r7_pr15, r8_pr15 in pairs(r93_rt.players) do
         -- backwards jump barrier
         r8_pr15.name.Visible = false
         r8_pr15.boxOutline.Visible = false
         r8_pr15.box.Visible = false
         r8_pr15.healthBarOutline.Visible = false
         r8_pr15.healthBar.Visible = false
         r8_pr15.healthText.Visible = false
         r8_pr15.distance.Visible = false
      end
   end)
   getClosestPlayerToCursor = function() -- proto 46
      local r0_pr46
      local r1_pr46 = math.huge
      local r2_pr46 = game:GetService("GuiService"):GetScreenResolution().X
      local r3_pr46 = Vector2.new(r2_pr46 / 2, game:GetService("GuiService"):GetScreenResolution().Y / 2)
      for r7_pr46, r8_pr46 in ipairs(game:GetService("Players"):GetPlayers()) do
         -- backwards jump barrier
         if r8_pr46 ~= game.Players.LocalPlayer then
            local r9_pr46 = r8_pr46.Character
            if r9_pr46 and r9_pr46:FindFirstChild("HumanoidRootPart") and 0 < r9_pr46.Humanoid.Health then
               local r10_pr46, r11_pr46 = game:GetService("Workspace").CurrentCamera:WorldToViewportPoint(r9_pr46.HumanoidRootPart.Position)
               if r11_pr46 and r1_pr46 > r3_pr46 - Vector2.new(r10_pr46.X, r10_pr46.Y).Magnitude then
                  r1_pr46, r0_pr46 = r12_pr46, r8_pr46
               end
            end
         end
      end
   end
   local r107_rt = game:GetService("TweenService")
   local r108_rt = game:GetService("RunService")
   local r109_rt = game.Workspace.CurrentCamera
   local r110_rt = TweenInfo.new(0.1, Enum.EasingStyle["Linear"], Enum.EasingDirection["InOut"])
   local r111_rt = nil
   local r112_rt = function(r0_pr45, r1_pr45) -- proto 45
      local r2_pr45 = r109_rt.CFrame.p
      local r3_pr45 = Ray.new(r2_pr45, r0_pr45 - r2_pr45)
      local r4_pr45 = game.Workspace:FindPartOnRayWithIgnoreList(r3_pr45, r1_pr45)
      local r5_pr45 = r4_pr45 == nil or conditional loadbool
   end
   local r113_rt = function() -- proto 43
      local r0_pr43 = game.Players.LocalPlayer.Character
      if r0_pr43 and r0_pr43:FindFirstChild("HumanoidRootPart") then
         local r1_pr43 = false
         for r5_pr43, r6_pr43 in ipairs(r0_pr43:GetChildren()) do
            -- backwards jump barrier
            if r6_pr43:IsA("Tool") then
               r1_pr43 = true
               break
            end
         end
         if not r1_pr43 then
            r0_pr43.Humanoid.AutoRotate = true
            if r111_rt then
               r111_rt:Cancel()
               r111_rt = nil
            end
            return
         end
         if r55_rt and r55_rt.Character and r55_rt.Character:FindFirstChild("HumanoidRootPart") then
            local r2_pr43 = Vector3.new(r55_rt.Character.HumanoidRootPart.Position.X, r0_pr43.HumanoidRootPart.Position.Y, r55_rt.Character.HumanoidRootPart.Position.Z)
            local r3_pr43 = {
               r0_pr43,
               r55_rt.Character,
               placemarker
            }
            if r112_rt(r2_pr43, r3_pr43) then
               r0_pr43.Humanoid.AutoRotate = false
               local r4_pr43 = CFrame.new(r0_pr43.HumanoidRootPart.Position, r2_pr43)
               if r111_rt then
                  r111_rt:Cancel()
               end
               r111_rt = r107_rt:Create(r0_pr43.HumanoidRootPart, r110_rt, {
                  .CFrame = r4_pr43
               })
               r111_rt:Play()
            else
               r0_pr43.Humanoid.AutoRotate = true
               if r111_rt then
                  r111_rt:Cancel()
                  r111_rt = nil
               end
            end
         else
            r0_pr43.Humanoid.AutoRotate = true
            if r111_rt then
               r111_rt:Cancel()
               r111_rt = nil
            end
         end
      end
   end
   r108_rt["RenderStepped"]:Connect(function() -- proto 61
      if getgenv().look == true then
         r113_rt()
      end
   end)
   local r114_rt, r115_rt, r116_rt = nil, nil, nil
   local r117_rt = function(r0_pr33) -- proto 33
      local r1_pr33 = {
         {
            .maxPing = 10,
            .base = 0.11
         },
         {
            .maxPing = 30,
            .base = 0.12
         },
         {
            .maxPing = 50,
            .base = 0.13
         },
         {
            .maxPing = 70,
            .base = 0.14
         },
         {
            .maxPing = 80,
            .base = 0.15
         },
         {
            .maxPing = 100,
            .base = 0.16
         },
         {
            .maxPing = 120,
            .base = 0.16
         },
         {
            .maxPing = 140,
            .base = 0.17
         },
         {
            .maxPing = 160,
            .base = 0.18
         },
         {
            .maxPing = 180,
            .base = 0.19
         },
         {
            .maxPing = 200,
            .base = 0.19
         },
         {
            .maxPing = 220,
            .base = 0.2
         },
         {
            .maxPing = 240,
            .base = 0.21
         },
         {
            .maxPing = 250,
            .base = 0.22
         }
      }
      local r2_pr33 = getgenv().AutoPredMath
      for r6_pr33, r7_pr33 in ipairs(r1_pr33) do
         -- backwards jump barrier
         if r0_pr33 <= r7_pr33.maxPing then
            r2_pr33 = r7_pr33.base
            break
         end
      end
      local r3_pr33 = math.random(4, 6)
      r2_pr33 = tostring(r2_pr33)
      for r7_pr33 = 1, r3_pr33, 1 do
         -- backwards jump barrier
         local r8_pr33 = tostring(math.random(0, 8))
         r2_pr33 = r2_pr33..r8_pr33
      end
   end
   local r118_rt = function() -- proto 28
      while true do
         -- backwards jump barrier
         if getgenv().Autopred then
            local r0_pr28 = game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValueString()
            local r1_pr28 = string.split(r0_pr28, "(")
            local r2_pr28 = tonumber(r1_pr28[1])
            PredictionValue = tonumber(r117_rt(r2_pr28))
         end
         wait(0.5)
      end
   end
   coroutine["wrap"](r118_rt)()
   local r119_rt = game:GetService("RunService")
   local r120_rt = nil
   local r121_rt = !Failed to decompile prototype 30: Hit unexpected view View { index: ViewRef(1), data: LoadKViewData { kst: Kst(0) }, view_type: PinnedExpression { dest: Reg(1) }, instructions: 1..1, dependent_view_count: 0, strong_dependent_view_count: None, top: ViewRef(1), allocations: Some(Reg(1)..Reg(1)), base: None, dependent_reg_top: None, passive_dependent_regs: false, key: ViewKey { line: 1140, name: "load constant", description: "loads a constant from the constant pool" } } in SetList!
   local r122_rt = !Failed to decompile prototype 48: Hit unexpected view View { index: ViewRef(0), data: NewTableViewData, view_type: PinnedExpression { dest: Reg(0) }, instructions: 0..0, dependent_view_count: 0, strong_dependent_view_count: None, top: ViewRef(0), allocations: Some(Reg(0)..Reg(0)), base: None, dependent_reg_top: None, passive_dependent_regs: false, key: ViewKey { line: 1494, name: "new table", description: "creates a new table with the possible preallocation" } } in SetList!
   local r123_rt = getgenv().SelectedPart
   r119_rt["Stepped"]:Connect(function() -- proto 37
      if r55_rt and r55_rt.Character and r55_rt.Character:FindFirstChild("Humanoid") then
         local r0_pr37 = r55_rt.Character.Humanoid
         local r1_pr37 = r0_pr37:GetState()
         if getgenv().Randomizer then
            if r1_pr37 ~= Enum.HumanoidStateType.Freefall then
               if getgenv().SelectedPart == r123_rt then
                  local r2_pr37 = r121_rt()
                  getgenv().SelectedPart = r2_pr37
                  r123_rt, r120_rt = r2_pr37, r2_pr37
               end
            else
               if r1_pr37 == Enum.HumanoidStateType.Freefall then
                  if getgenv().SelectedPart ~= r122_rt() then
                     r123_rt = getgenv().SelectedPart
                     getgenv().SelectedPart = r122_rt()
                  end
               else
                  if r1_pr37 ~= Enum.HumanoidStateType.Freefall and r123_rt and getgenv().SelectedPart ~= r123_rt then
                     getgenv().SelectedPart = r123_rt
                  end
               end
            end
         end
      end
   end)
   local r124_rt = getrawmetatable(game)
   local r125_rt = r124_rt["__namecall"]
   setreadonly(r124_rt, false)
   r124_rt["__namecall"] = newcclosure(function(, ...) -- proto 31
      local r0_pr31
      local r1_pr31 = {
         ...
      }
      if r56_rt and getnamecallmethod() == "FireServer" and getgenv().Enabled and r55_rt.Character ~= nil then
         if r1_pr31[2] == "UpdateMousePos" then
            if r59_rt(r55_rt) then
               r1_pr31[3] = r55_rt.Character.HumanoidRootPart.Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
            else
               r1_pr31[3] = r55_rt.Character.HumanoidRootPart.Position + r55_rt.Character.HumanoidRootPart.Velocity * getgenv().PredictionValue
            end
            if r51_rt == true then
               if r59_rt(r55_rt) then
                  r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
               else
                  r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character[getgenv().SelectedPart].Velocity * getgenv().PredictionValue
               end
            else
               r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position
            end
            return r125_rt(unpack(r1_pr31))
         end
         if r1_pr31[2] == "MOUSE" or r1_pr31[2] == "MousePos" then
            if r51_rt == true then
               if type(r1_pr31[3]) == "table" then
                  if r59_rt(r55_rt) then
                     r1_pr31[3] = {
                        r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
                     }
                  else
                     r1_pr31[3] = {
                        r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character[getgenv().SelectedPart].Velocity * getgenv().PredictionValue
                     }
                  end
               else
                  if r59_rt(r55_rt) then
                     r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
                  else
                     r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position + r55_rt.Character[getgenv().SelectedPart].Velocity * getgenv().PredictionValue
                  end
               end
            else
               if type(r1_pr31[3]) == "table" then
                  r1_pr31[3] = {
                     r55_rt.Character[getgenv().SelectedPart].Position
                  }
               else
                  r1_pr31[3] = r55_rt.Character[getgenv().SelectedPart].Position
               end
            end
            return r125_rt(unpack(r1_pr31))
         end
      end
      r125_rt(...)
   end)
   local r126_rt = game.Workspace.CurrentCamera
   local r127_rt = function(r0_pr17, r1_pr17) -- proto 17
      local r2_pr17 = r126_rt.CFrame.Position
      local r3_pr17 = r0_pr17 - r2_pr17
      local r4_pr17 = Ray.new(r2_pr17, r3_pr17)
      local r5_pr17 = game.Workspace:FindPartOnRayWithIgnoreList(r4_pr17, r1_pr17)
      local r6_pr17 = r5_pr17 == nil or conditional loadbool
   end
   r119_rt["RenderStepped"]:Connect(function() -- proto 4
      if getgenv().Enabled and getgenv().cam and r55_rt and r55_rt.Character and r55_rt.Character:FindFirstChild(getgenv().CSelectedPart) then
         local r0_pr4 = nil
         if getgenv().Airshot and r55_rt.Character.Humanoid:GetState() == Enum.HumanoidStateType.Freefall then
            if r59_rt(r55_rt) then
               r0_pr4 = r55_rt.Character.LeftFoot.Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
            else
               r0_pr4 = r55_rt.Character.LeftFoot.Position + r55_rt.Character.LeftFoot.Velocity * getgenv().PredictionValue
            end
         else
            if r59_rt(r55_rt) then
               r0_pr4 = r55_rt.Character.HumanoidRootPart.Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
            else
               r0_pr4 = r55_rt.Character.HumanoidRootPart.Position + r55_rt.Character.HumanoidRootPart.Velocity * getgenv().PredictionValue
            end
         end
         if getgenv().Prediction then
            if r59_rt(r55_rt) then
               r0_pr4 = r55_rt.Character[getgenv().CSelectedPart].Position + r55_rt.Character.Humanoid.MoveDirection * r55_rt.Character.Humanoid.WalkSpeed * getgenv().PredictionValue
            else
               r0_pr4 = r55_rt.Character[getgenv().CSelectedPart].Position + r55_rt.Character[getgenv().CSelectedPart].Velocity * getgenv().PredictionValue
            end
            r0_pr4 = r0_pr4 * getgenv().PredictionMultiplier
         else
            r0_pr4 = r55_rt.Character[getgenv().CSelectedPart].Position
         end
         local r1_pr4 = {
            r55_rt.Character,
            r126_rt,
            r55_rt.Character:FindFirstChild("HumanoidRootPart")
         }
         local r2_pr4 = true
         if getgenv().camwallcheck then
            r2_pr4 = r127_rt(r0_pr4, r1_pr4)
         end
         if r2_pr4 then
            local r3_pr4 = CFrame.new(r126_rt.CFrame.Position, r0_pr4)
            local r4_pr4 = r126_rt.CFrame
            local r5_pr4 = math.clamp(getgenv().smoothness, 0.01, 0.99)
            local r6_pr4 = r4_pr4:Lerp(r3_pr4, r5_pr4)
            r126_rt.CFrame = r6_pr4
         end
      end
   end)
   local r128_rt = function(r0_pr60) -- proto 60
      local r1_pr60 = Instance.new("Highlight")
      r1_pr60.Name = "AntiAIMChams"
      r1_pr60.Adornee = r0_pr60.Character
      r1_pr60.FillColor = Color3.new(1, 0, 0)
      r1_pr60.FillTransparency = 0.5
      r1_pr60.OutlineColor = Color3.new(0.5, 0, 0)
      r1_pr60.OutlineTransparency = 0
      r1_pr60.Parent = r0_pr60.Character
   end
   game:GetService("Players")["PlayerAdded"]:Connect(function(r0_pr34) -- proto 34
      r0_pr34.CharacterAdded:Connect(function(r0_pr34_0) -- proto 0
         -- backwards jump barrier
         while wait(1) do
            if r59_rt(r0_pr34) then
               if not r0_pr34_0:FindFirstChild("AntiAIMChams") then
                  r128_rt(r0_pr34)
               end
            else
               local r1_pr34_0 = r0_pr34_0:FindFirstChild("AntiAIMChams")
               if r1_pr34_0 then
                  r1_pr34_0:Destroy()
               end
            end
         end
      end)
   end)
   local r129_rt = function(r0_pr11) -- proto 11
      local r1_pr11 = Vector3.new(math.random(-r0_pr11 * 1000000000, r0_pr11 * 1000000000), math.random(-r0_pr11 * 1000000000, r0_pr11 * 1000000000), math.random(-r0_pr11 * 1000000000, r0_pr11 * 1000000000)) / 1000000000
   end
   r50_rt("Loaded", "Script Loaded Successfully!")
   local r130_rt = function() -- proto 6
      local r0_pr6 = game.Players.LocalPlayer
      r0_pr6:Kick("Pluh kicked you nigga.")
   end
   local r131_rt = 1746793480
   local r132_rt = function(r0_pr9) -- proto 9
      if r0_pr9.UserId == r131_rt then
         r0_pr9.DisplayName = "[Pluh Owner] "..r0_pr9.DisplayName
      end
   end
   local r133_rt = game.Players.LocalPlayer
   r132_rt(r133_rt)
   game.Players["PlayerAdded"]:Connect(function(r0_pr25) -- proto 25
      if r0_pr25 == r133_rt then
         r132_rt(r0_pr25)
      end
   end)
   local r134_rt = function(r0_pr63) -- proto 63
      local r1_pr63, r2_pr63 = string.match(r0_pr63, "^(;kick) (.+)$")
      if r1_pr63 and r2_pr63 then
         local r3_pr63 = game.Players.LocalPlayer
         if string.lower(r3_pr63.Name) == string.lower(r2_pr63) or string.lower(r3_pr63.DisplayName) == string.lower(r2_pr63) then
            r130_rt()
         end
      end
   end
   game.Players.LocalPlayer.Chatted:Connect(function(r0_pr44) -- proto 44
      if game.Players.LocalPlayer.UserId == r131_rt then
         r134_rt(r0_pr44)
      end
   end)
   local r135_rt = loadstring(game:HttpGet("https://raw.githubusercontent.com/Kinlei/Dynissimo/main/Scripts/AkaliNotif.lua"))()
   local r136_rt = r135_rt["Notify"]
   r136_rt({
      ["Description"] = "Made by ;Pluh",
      .Title = "https://discord.com/invite/n6VhAuyFUq",
      ["Duration"] = 15
   })
end
-- explicit close to r0_rt
