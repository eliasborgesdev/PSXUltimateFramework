# PSX Ultimate Framework 1.0

![PSX Ultimate Framework](Assets/PSXFramework/Editor/PSXInspectorBanner.png)

[English](README.md) | [Português](README-PT-BR.md)

**😎 Crie o jogo retrô que você sempre quis fazer! 😎**

Gosta de pixels gigantes, texturas tremendo, neblina misteriosa e aquela estética nostálgica de VHS? Você chegou ao lugar certo! :D

O **PSX Ultimate Framework** é um kit audiovisual gratuito e modular para Unity. Seja um jogo de terror, aventura ou algo completamente maluco, escolha suas ferramentas e crie do seu jeito. Sem player controller ou inventário: seu jogo, suas regras.

Disponível para **URP e Built-in Render Pipeline**.

## 🎮 Escolha sua edição

| Edição | Situação |
|---|---|
| URP Edition | Principal, recomendada e em desenvolvimento ativo |
| Built-in Legacy Edition | Prévia, teste inicial bem-sucedido; compatibilidade limitada, sem futuras atualizações previstas |

A **URP** é a edição principal e a referência da lista de funcionalidades abaixo. A **Built-in** é uma alternativa legada independente, disponibilizada no estado em que se encontra. Algumas funcionalidades podem apresentar diferenças, estar incompletas ou não funcionar corretamente. A neblina na água transparente, recepção de sombras reais, luzes reais adicionais e renderização distante do Terrain não têm equivalência completa; o Terrain é experimental. Não há previsão de manutenção contínua ou novas funcionalidades para Built-in.

## 📦 Download

Baixe o ZIP correspondente ao seu pipeline pela página oficial no itch.io, indicada na seção **About** do repositório. Este repositório contém apenas documentação e suporte.

> ⚠️ Instale somente uma edição por projeto. Não misture arquivos, cenas ou presets da URP e Built-in.

## ✨ O que vem no pacote

| Módulo | Recursos |
|---|---|
| 🎨 | Materiais retrô, vidro, Terrain, camadas e lava |
| 📺 | Pixelização, cores, dithering, Fog, Bloom, Vignette, RGB Split, Bleach, Grain, CRT e VHS |
| 🌊 | Água, espuma, absorção, flutuação, respingos e chuva |
| 🌿 | Vento, partículas, Boids, vegetação interativa e umidade |
| 💡 | Luzes falsas, halos, cones, sombras e flicker |
| ⛈️ | Céu procedural, dia/noite, neblina local e clima |
| 📼 | Filmadora, FPS visual/real e áudio retrô |
| 🛠️ | Presets JSON, conversão, qualidade, diagnóstico e demos |

## 🚀 Comece aqui

### URP Edition

1. Crie um projeto Universal 3D na Unity 6.5 (6000.5), com URP e Render Graph. Faça backup se já tem um projeto.
2. Feche a Unity e mescle a pasta `Assets` do ZIP com a do projeto. Preserve todos os `.meta`.
3. Abra a Unity e confira o Console. Em `Tools > PSX Ultimate Framework > Welcome & Tools`, abra o Setup opcional ou configure manualmente o Universal Renderer Data ativo: adicione **PSX Retro Renderer Feature** uma única vez e atribua `Shaders/RetroScreen.shader` se necessário.
4. Para efeitos de tela, use câmera Base com Post Processing ligado. Crie um Global Volume com Profile e adicione `Add Override > PSX Ultimate Framework > 01 - Retro Screen`. Marque as caixas de override e ajuste intensidade/pixelização.
5. Para água e neblina use Depth Texture, After Opaques quando disponível, MSAA Off e Water Depth Capture ativo. Comece com Render Scale 1.
6. Em `Quality > Create Demo Scene`, gere uma cena nova, salve e abra somente ela antes de Play. As demos não reinstalam a feature. Para atualizar, basta mesclar os arquivos; não rode Setup novamente.

### Built-in Legacy Edition

1. Crie um projeto novo 3D Built-in na Unity 6.5 (renderização Forward). Faça backup e feche a Unity antes de mesclar a pasta `Assets` do ZIP. Preserve os `.meta`.
2. Abra a Unity e confira o Console. Selecione a Main Camera e acesse `Tools > PSX Ultimate Framework Built-in > Setup > Add Camera Effects`.
3. Ative Capture Depth e Screen Effects; desative MSAA para os primeiros testes.
4. Crie um perfil em `Create Profile > Authentic PSX` e atribua ao Base Profile do PSX Builtin Camera. Ou use `Setup > Create Basic Demo Scene` para experimentar uma cena pronta.
5. Siga o manual Built-in para os demais módulos. Não é necessário instalar Post Processing, URP ou SRP Core.

## 🧪 Compatibilidade

| Requisito | URP | Built-in Legacy |
|---|---|---|
| Unity 6.5 | Testada durante o desenvolvimento | Teste inicial do desenvolvedor bem-sucedido |
| Unity 6.0–6.4 | Não testadas oficialmente | Não testadas oficialmente |
| Render Graph | Obrigatório | Não necessário |
| Pacote Post Processing | Não necessário | Não necessário |
| HDRP | Não suportado | Não suportado |

Versões anteriores da Unity 6 podem funcionar, mas a compatibilidade não é garantida. XR, mobile e outras plataformas não foram certificados. A Built-in ainda não passou por validação completa de todos os módulos e builds standalone.

## 📚 Documentação

| Edição | Português | English |
|---|---|---|
| URP | [Manual](Assets/PSXFramework/Documentation/MANUAL-PT-BR.md) | [Manual](Assets/PSXFramework/Documentation/MANUAL-EN.md) |
| Built-in | [Manual](docs/builtin/MANUAL-PT-BR.md) | [Manual](docs/builtin/MANUAL-EN.md) |

[Histórico](CHANGELOG.md) · [Avisos de terceiros](THIRD-PARTY-NOTICES.txt)

## 🐛 Suporte

Use Issues para erros reproduzíveis na URP e Discussions para dúvidas e sugestões. Limitações da Built-in podem ser discutidas, mas não há promessa de correções ou suporte contínuo. Informe a edição, versão da Unity e passos para reproduzir. Não envie o ZIP do framework, credenciais ou arquivos privados do projeto.

## 📜 Licença

Gratuito para projetos pessoais e comerciais, créditos opcionais. Você pode modificar para uso próprio e vender jogos finais. Não redistribua nem revenda o asset, nem reivindique autoria. Código-fonte disponível sob licença própria, **não open source**. Leia [a licença](LICENSE-PT-BR.txt).

Desenvolvimento assistido por IA, com direção e testes do desenvolvedor. Projeto independente, sem afiliação com Sony, PlayStation ou Unity.

**Bom desenvolvimento! :D**
