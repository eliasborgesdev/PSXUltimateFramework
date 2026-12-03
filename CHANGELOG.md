1.2.1 | Unity 6.5 Compilation Hotfix
- Corrigido CS0619 em PSXAtmosphericEmitter: a troca de material e detectada pela referencia armazenada, sem depender de GetInstanceID ou EntityId. A simulacao e presets permanecem iguais.
- Shaders, Renderer Feature, fisica de liquidos e metadados identicos a 1.2. Contact Foam precisa ser retestado apos a compilacao; nao foi identificada regressao no codigo de captura comparado a 1.0/1.1.
- Consulte o teste de regressao no inicio de TESTE-AGUA.txt. Compilacao e GPU nao executadas neste ambiente.

1.2 — Water & Liquid Physics
- PSX Liquid Volume: região horizontal, profundidade, densidade relativa, arrasto, correnteza e vento opcional.
- PSX Buoyant Body: amostras distribuídas, forças de flutuação/torque, afundamento, gizmos e ajuste de amostras.
- PSX Liquid Effects: anéis e respingos procedurais, pools limitados e opcionais; sem deformação física da malha.
- PSX Underwater View: peso suave de Volume dedicado, baseado na profundidade da câmera; cor e vinheta.
- Shader Lava procedural HDR com ondas e crostas; física opcional via componentes compartilhados.
- Menus de criação, Hub, demo independente, documentação e validação de shaders.
- Todos os arquivos Runtime e shaders da 1.1 preservados; sem alterações nos passes de fog/água. Licença intacta.
- Modelo de flutuação aproximado, superfície horizontal, sem refração/colisão de ondas, dano ou gameplay. Compilação, GPU e build pendentes.

1.1 — Environmental Foundation / PSX Ultimate Framework
- Novo nome público e menus Tools/Add Override; pasta, shader paths, namespaces e GUIDs antigos preservados.
- Controlador global de vento, direção XZ, intensidade, rajadas e prioridade.
- Integração opcional da vegetação com vento global sem alterar vento local.
- Shader procedural de partículas e emissor Particle System: chuva, neve, cinzas, poeira e folhas; presets editáveis.
- Criação rápida, Hub, validação e nova cena demonstrativa; guia TESTE-AMBIENTE.txt.
- Renderização de tela e água intactas. Licença 1.0 mantém as condições anteriores, com novo nome.
- Compilação, GPU, build e integração transparente com Fog pendentes. Sem física/clima completo nesta versão.

# Changelog

## 1.0.0 | Public Release - 2026-12-02

- Promoted the user-approved 0.9.1 candidate to the 1.0 distribution package.
- Added bilingual custom asset license, third-party notices, public README and current installation guide.
- Updated version labels in the Editor Hub, Setup, material help and validation output.
- Kept all runtime files, HLSL/ShaderLab files, serialized names, defaults and existing Unity GUIDs unchanged.
- No new graphical effects, water physics, platform certification or performance claims.

## Previous milestones

| Version | Changes |
|---|---|
| 0.9.1 | Inspector organization, DisplayInfo, validation tools and demo generator |
| 0.9 | Editor Hub, material/volume inspectors, eight presets |
| 0.8.2 | Water surface depth integration with fog |
| 0.8.1 | Conservative rendering optimizations, Economy Bloom |
| 0.8 | Vertical water depth absorption |
| 0.7.2 | Dedicated water depth capture and absorption diagnostics |
| 0.7.1 | Procedural water, contact foam and transparency rework |
| 0.7 | Environment tools, water and vegetation improvements, native Terrain integration |
| 0.6 | VHS signal |
| 0.5 | CRT, finer grain, RGB modes and categorized overrides |
| 0.4 | Bloom, Vignette, RGB Split, Bleach Bypass, Film Grain |
| 0.3–0.3.3 | Fog, environmental shaders and depth hotfixes, decimal controls |
| 0.2–0.2.1 | Retro screen rendering controls and URP integration fixes |
| 0.1–0.1.2 | Foundation and initial shader/renderer fixes |

See the original detailed history in `Assets/PSXFramework/Documentation/CHANGELOG.txt`.
