# 📘 PSX Ultimate Framework 1.0 | Built-in Legacy Preview | Manual completo

Os nomes em inglês correspondem à interface da Unity. Todos os caminhos de menu começam em `Tools > PSX Ultimate Framework Built-in`, salvo indicação contrária. Não precisa ativar tudo: escolha os módulos do seu jogo.

## 1. Instalação e primeiros passos

Esta é uma **prévia legada com testes iniciais do desenvolvedor, sem validação completa** para Unity 6.5 com Built-in Render Pipeline, separada da edição URP. Comece em um projeto 3D Built-in novo, câmera Forward, Windows Direct3D 11/12. Não exige URP, HDRP, SRP Core ou Post Processing Stack. A filmadora usa Unity UI; TMP é opcional. Outras versões e plataformas não foram certificadas.

1. Faça backup. Feche a Unity e copie a pasta Assets do ZIP para a raiz de um **projeto Built-in novo**. Não misture com a URP. Preserve os arquivos .meta desta edição.
2. Abra a Unity e confira o Console. Selecione a Main Camera e acesse `Tools > PSX Ultimate Framework Built-in > Setup > Add Camera Effects`. Habilite Capture Depth e Screen Effects. Desligue MSAA na câmera e anti-aliasing em Quality para os testes iniciais.
3. Crie um preset em `Create Profile > Authentic PSX` e atribua em Base Profile no PSX Builtin Camera. Abra o perfil, clique em cada efeito para editá-lo. Base Profile usa todos os valores; volumes globais misturam apenas overrides marcados. Adicione efeitos no Inspector do perfil. Setup > Create Global Effects Volume cria um volume independente; Weight e Priority controlam a mistura. Apenas volumes globais são implementados; Volume Mask seleciona camadas.
4. Use `Setup > Create Basic Demo Scene`, abra somente a cena salva e pressione Play. Teste os demais demos depois.
5. Água usa Capture Depth, a textura nativa de profundidade opaca. Ao contrário da URP, a superfície transparente da água não tem captura especial para Fog. Desligue o Fog nativo em Lighting ao testar a neblina PSX para não acumular os dois efeitos.

## 2. Materiais básicos e efeitos de tela

Em `Create Material`, escolha Retro Surface ou Vegetation e aplique a um MeshRenderer. Base Texture/Color definem a aparência; Point Sampling deixa pixels nítidos; Vertex Snapping movimenta os vértices em uma grade; Affine Distortion aproxima a interpolação de textura antiga. Lighting Mode alterna Unlit, Vertex Lit, Pixel Lit e Flat Lit. Ajuste Alpha Clipping para recortes e Face Culling para faces visíveis. Use malhas subdivididas quando precisar de deformações.

| Override | Para que serve |
|---|---|
| Retro Screen | Pixelização por resolução ou escala, quantização de cores inclusive fracionária e dithering. |
| Distance Fog | Neblina por distância, altura, ruído e zonas locais. |
| Retro Bloom | Brilho estilizado, Full/Economy. |
| Vignette | Escurece bordas da imagem. |
| RGB Split | Separa canais; modos Classic, Red Cyan e Magenta Green. |
| Bleach Bypass | Contraste e dessaturação. |
| Film Grain | Grão de filme, incluindo acabamento fino. |
| CRT | Simula monitor de tubo. |
| VHS | Simula sinal de fita e distorções analógicas. |

Crie perfis prontos pelo menu Create Profile: Authentic PSX, Modern Retro, Low Color, Analog Horror, CRT Arcade, Silent Fog, Clean VHS e Soft Film. Ajuste overrides individualmente; cada efeito é opcional. O Volume Mask da câmera precisa incluir a camada do Volume.

## 3. Água e lava

Crie Opaque Water ou Transparent Water em um Plane horizontal. Wave Height, Frequency e Speed definem ondas; use malha subdividida. Ripple Intensity cria pequenas variações; Crest Intensity controla espuma nas cristas; Contact Intensity/Width/Softness/Breakup controlam o contorno dos objetos. Depth Range e Absorption Strength/Density definem cor e absorção conforme profundidade. Surface Opacity controla a transparência. Rain Ripples recebe chuva global ou Local Rain Preview; não depende de colisões reais. Lava possui fluxo, crostas, brilho e ondas, sem dano automático.

Para testar espuma: coloque um cubo opaco atravessando a água, desative temporariamente Fog e outros efeitos, Contact Intensity 1, Width .45, Softness .25, Breakup 0, Crest 0. Use Foam Color vermelha. Water Preview: Capture verde = geometria detectada, ciano = sem geometria, magenta = captura indisponível. Contact mostra a máscara; Depth e Absorption mostram as outras etapas. Confira Capture Depth e MSAA Off. Em Normal volte à aparência final.

Limites: profundidade de tela, não refração ou reflexos físicos; outros transparentes podem não fornecer profundidade. A neblina usa a profundidade da superfície composta da água.

## 4. Física dos líquidos

1. Remova o collider sólido da superfície de água; crie chão separado abaixo. Em Water, use Add Liquid Volume to Selected Surface, Depth 4 e Density 1 (lava 2.5).
2. Crie cubos com Collider e Rigidbody não kinematic; use Add Buoyancy to Selected Objects. Body Density .5 flutua e 1.6 afunda na água. Immersion Band e sample points ajustam estabilidade; Current move os objetos e Drag resiste ao movimento.
3. Na água, Add Ripples and Splashes; no corpo, Emit Effects. Configure velocidade mínima, intervalo e raio. Na câmera, Add Underwater View to Selected Camera para cor e vinheta quando submersa. Use máscaras de Volume distintas se houver múltiplas câmeras.
4. Create Liquid Physics Demo Scene oferece exemplo pronto. As ondas são amostradas aproximadamente; líquidos horizontais, sem simulação completa de fluidos ou regras de gameplay.

## 5. Partículas e vento

Em Environment, crie Rain, Snow, Ash, Dust ou Leaves. O Atmospheric Emitter usa Particle System dedicado; Follow Main Camera ou Follow Target define a área seguida, Intensity/Particles Per Second/Max Particles/Lifetime controlam densidade e Fall Speed, Turbulence, Wind Influence ajustam movimento. Apply selected preset repõe os parâmetros. Use Shape e textura opcional para variar o visual.

Create Global Wind controla Direction XZ, Strength, Gust Strength/Frequency e Priority. Em Vegetation, Global Wind Influence 1 e Wind Strength local 0 isolam o vento global. Raiz local Y=0 e Bend Height adequada. A chuva não detecta telhados, neve não acumula; as partículas transparentes podem conflitar com fog de profundidade. Create Environment Demo Scene para testar.

## 6. Iluminação retrô

Em Lighting, use Presets > Warm Street Lamp, Cold Street Lamp ou Flickering Fluorescent. Light Beam é um cone oco transparente; Halo é brilho orientado à câmera; Ground Light projeta uma mancha plana em collider. Fake Point Light adiciona luz artificial nos materiais compatíveis: Fake Light Influence 1 e Lighting Mode diferente de Unlit. Até oito luzes globais por prioridade. Luzes falsas não calculam oclusão.

Selecione um objeto e use Add Blob Shadow to Selected Objects; o chão precisa de Collider, e a sombra segue a altura e a normal do chão. Add Flicker to Selected Light controla luz PSX ou Unity (Smooth, Fluorescent, Pulse, Broken). Configure cor, intensidade e alcance; para comparar, reduza a Directional Light. Create Lighting Demo Scene reúne os efeitos. Projeções planas não são decals ou iluminação volumétrica física.

## 7. Materiais avançados e Terrain

Layered Surface combina base e duas camadas Overlay, com textura, cor, tiling, offset, intensidade e Multiply/Color Blend/Add. Máscara RGB: vermelho para camada 1, verde para 2. Dirty Surface e Wet Surface são presets. Local Wetness/Global Wetness Influence controlam escurecimento e brilho estilizado; Materials > Create Global Wetness oferece controle compartilhado.

Retro Glass/Frosted Glass: ajuste Face Opacity, Edge Opacity/Sharpness, Dirt Strength e Procedural Frost; teste com Quad diante de objeto opaco. Não há refração nem blur real. PSX Terrain: crie Terrain e até quatro Terrain Layers, selecione o terreno e use Materials > Prepare Selected Terrain. Draw Instanced fica desligado; sem basemap distante dedicado, normal maps ou passes próprios de ShadowCaster/Meta. O Terrain nativo continua sendo uma opção. Create Advanced Materials Demo Scene para comparação.

## 8. Boids e vegetação viva

Em Living Environment, Create Fish School, Bird Flock ou Insect Swarm. Agent Prefab troca o modelo; use prefab visual sem gameplay/Rigidbody dinâmico. Count, Area Size, Speed, Neighbor Radius, Separation, Alignment, Cohesion, Boundary Strength, Wander, Simulation Hz controlam o grupo. Rebuild flock aplica mudanças de população/modelo em Play. Não há desvio de obstáculos; modelos procedurais padrão não são animados.

Add Vegetation Interactor to Selected Objects cria ponto de deformação visual; ajuste Radius e Strength. No material, Interaction Influence 1, Bend Height apropriada e malha subdividida. Até oito interatores por prioridade; colliders não se deformam. Rain Influence, Local Wetness, Global Wetness Influence, Wet Darkening, Wet Highlight e Rain Flutter controlam reação às gotas. Na água, Global Rain Influence 1 e Local Rain Preview 0 recebem anéis procedurais da chuva. Create Living Environment Demo Scene testa os módulos juntos.

## 9. Neblina e céu

No Distance Fog, configure Intensity 1, Start 3, End 25, Sky Fog 1 e Horizon Match 1. A borda do chão precisa estar além do End. Ground Fog Density .35, Top 1.5, Thickness 2 criam neblina rasteira; Noise Strength/Scale/Speed animam; Exponential Blend/Density mudam distribuição. Ative overrides. Para isolar uma zona, use Atmosphere and Sky > Create Local Fog Zone, Radius 3, Density .8, cor vermelha e Local Fog Influence 1; a esfera é gizmo, não malha. Até oito zonas por câmera.

Crie Day/Sunset/Night Sky Material e atribua em Lighting > Environment > Skybox Material; câmera com fundo Skybox. Time of Day, Azimuth, exposição, cores e Retro Finish ajustam céu; Sol/Lua/Stars controlam discos, fases e estrelas. Cloud Shape oferece Cumulus, Stratus, Cirrus e Pixel Blocks; Coverage, Scale, Stretch, Rotation, Seed, Detail, Edge Softness, Horizon Fade e velocidade refinam. Para diagnosticar horizonte, reduza Cloud Minimum Elevation, aumente Horizon Fade, desligue Sky Angular Grid/Color Steps. Create Atmosphere Demo Scene inclui tudo. Nuvens não são volumes físicos.

## 10. Dia/noite e clima

Create Sky Time Controller: atribua Sky Material, ajuste Hour 12/0 para testar dia/noite, Animate Time e Day Length Seconds para ciclo. Drive Sun Light controla Directional Light opcional; Environment Influence, Lit Material Influence e Fog Color Influence afetam materiais PSX e água; Environment Light Influence por material permite ignorar. Drive Unity Ambient opcional para materiais nativos. Não recalcula GI baked.

Weather > Create or Connect Weather Manager conecta/cria Rain, Snow, Wind, Wetness e Lightning. Presets Clear, Overcast, Rain, Storm, Snow, Custom; Transition Seconds suaviza mudanças; Auto Cycle define sequência. Drive Sky e Material Lighting Influence escurecem cenário; Drive Fog é opt-in em cenas existentes (Volume separado). Lightning ajusta distância, largura, segmentos, intervalo e clarão; Test lightning / thunder em Play. Use sons próprios ou trovão procedural; desative clarões para acessibilidade. Clima global, sem telhados ou acúmulo de neve. Create Dynamic Weather Demo Scene para testar.

## 11. Filmadora, FPS e áudio

Retro Media > Create Camcorder Overlay cria Canvas no Editor. Text Backend Auto/TMP/Legacy Text, fontes opcionais, cor, tamanho, margens, Recording/Playback/Security/Custom, bolinha REC, bateria, relógio real/fictício, contador e guias. Para TMP, instale o pacote, crie um TMP Font Asset de sua fonte e atribua; Build / Rebuild Camcorder Canvas aplica mudanças. Home Video é opcional, instale a partir do ZIP original que você possui (Art/Fonts/HomeVideo) ou use o script local. Sem binários de fonte incluídos. Canvas não bloqueia cliques; overlay não grava vídeo nem recebe VHS automaticamente.

Add Visual Framerate to Selected Camera: PSX Builtin Camera, Screen Effects ligado, MSAA Off, FPS 15. Retém a imagem, não economiza GPU; UI e simulação continuam. Sem XR, stacking ou dynamic resolution certificados. Create Application Framerate Controller limita FPS real; Override VSync opcional, não altera fixedDeltaTime.

Add Retro Audio to Selected Source or Listener: presets Clean, PSX, EightBit, Radio, Tape, Underwater, Custom. Apply selected preset aplica valores; Mix 0 é bypass; Bit Depth/Sample Rate degradam sinal, High/Low Pass filtram, Drive satura, Noise é proporcional ao sinal, Output Gain ajusta saída. Comece Noise 0; não empilhe filtros sem intenção. Underwater é manual; não emula o hardware PS1 exatamente. Create Retro Media Demo Scene testa os três módulos.

## 12. Developer Toolkit

Abra Tools > PSX Ultimate Framework Built-in > Developer Toolkit em Edit Mode.

| Aba | Como utilizar |
|---|---|
| Presets | Selecione material/componente/profile; Use selected asset / component; Save custom preset in project ou Export settings JSON. Apply saved preset ou Import and apply JSON restaura valores em alvo compatível. Create new material / profile cria asset novo; Duplicate full asset preserva referências locais. |
| Materials | Selecione Standard opaco, Unlit/Texture ou Unlit/Color; Convert to PSX Surface copies cria cópias, sem reatribuir. Batch retro geometry aplica propriedades compatíveis em materiais PSX; Undo restaura. |
| Quality | Selecione Volume Profile; Full 17 amostras Bloom, Economy 9, Minimal sem Bloom; cria cópia. Não modifica pipeline, resolução ou VSync. |
| Diagnostics | Scan loaded scenes and active pipeline; Copy report/Save report; Run preset smoke test verifica ida e volta de valores e overrides. |

JSON não guarda texturas, referências de objetos, listas, scripts, keywords ou fila de renderização. Perfis existentes atualizam apenas efeitos presentes. Não é backup completo. Conversão não reproduz PBR completo, normal maps, emissão ou materiais transparentes. Relatórios podem conter nomes locais, revise antes de compartilhar.

## 13. Diagnóstico, integração e desempenho

| Sintoma | Verificação |
|---|---|
| Material rosa | Console, Built-in ativo e erros de shader. |
| Efeito de tela ausente | PSX Builtin Camera, Screen Effects, Base Profile ou volume global, Volume Mask/peso/overrides. |
| Espuma ausente | Capture/Contact, Capture Depth, MSAA Off, geometria opaca e Frame Debugger. |
| Fog corta horizonte | Intensity/Sky Fog/Horizon Match 1, End antes da borda, desative ruído inicialmente. |
| Objetos não escurecem | Sky Time e Environment Influence, material Environment Light Influence, Drive Sun Light/Ambient se necessário. |
| Filmadora invisível | Canvas e backend/font asset, Rebuild em Edit Mode. |
| Áudio ruidoso | Noise 0, Mix 0 para comparar, filtros simultâneos, Drive/Gain. |

Use os módulos que precisar; desative Capture Depth nas câmeras que não usam água dependente de profundidade. Limite partículas e boids, use Economy Bloom e teste GPU/CPU/Memory no Profiler. Os limites globais são escolhas de custo, não garantias de FPS. Execute Editor Validation, Preset Smoke Test e um build standalone. XR, HDRP, Deferred, stacking, mobile e outras plataformas não certificados. Ferramentas são audiovisuais, não player, inventário ou crafting.

Integração C#: namespace `EB.PSXFramework.Builtin`; Editor `EB.PSXFramework.Builtin.Editor`. Namespace, nomes de shaders e GUIDs separados; não migre cenas URP diretamente. Veja os tooltips dos Inspectors. Os testes iniciais do desenvolvedor foram bem-sucedidos; nem todos os módulos e builds standalone foram verificados. Profundidade, shaders, Terrain e integração exigem testes reais. A iluminação direcional e fake lights foram adaptadas; recepção de sombras reais e luzes reais adicionais não foram portadas.

## Licença

Consulte `LICENSE-PT-BR.txt` e `THIRD-PARTY-NOTICES.txt`. Uso pessoal/comercial gratuito, créditos opcionais, sem redistribuição do asset.
