# 🖼️ Computação Gráfica

## 📌 Tipo da Área
**Tipo:** [[Software]] / [[Hardware]] / [[Matemática Aplicada]]  
Computação Gráfica é a área da computação dedicada à geração, manipulação e exibição de imagens visuais por meio de algoritmos. Está presente em jogos, animações, simuladores, visualizações científicas e interfaces gráficas.

---

## 👨‍💻 Profissões Relacionadas
- [[Engenheiro de Computação Gráfica]]
- [[Desenvolvedor de Jogos]]
- [[Artista Técnico (Technical Artist)]]
- [[Especialista em Renderização]]
- [[Desenvolvedor de Engines 3D]]
- [[Pesquisador em Gráficos por Computador]]
- [[Animador Técnico (CG Artist)]]

---

## 📊 Nível de Especialização
- **Nível 1 - Generalista**: Relevante para desenvolvedores de front-end e interfaces.
- **Nível 2 - Reforçado**: Necessário em desenvolvimento de jogos e visualização científica.
- **Nível 3 - Especializado**: Fundamental para engenheiros de renderização, simuladores e engines gráficas.

---

## 🔒 Dificuldade de Aprendizado
| Nível        | Descrição |
|--------------|-----------|
| **Básico**   | Média — Conceitos gráficos básicos exigem lógica espacial e matemática |
| **Intermediário** | Alta — Inclui álgebra linear, geometria, otimizações e bibliotecas gráficas |
| **Avançado** | Muito Alta — Envolve arquitetura de shaders, ray tracing, física visual e algoritmos complexos

---

## 💻 Linguagens de Programação Utilizadas
- **[[C]]/[[cpp|C++]]** (desempenho e engines)
- **[[Python]]** (prototipagem, automação, Blender scripting)
- **[[GLSL]] / [[HLSL]] / [[Metal Shader Language]]** (programação gráfica em GPU)
- **[[JavaScript]] ([[WebGL]], [[Three.js]])** (aplicações gráficas para web)
- **[[Rust]]** (gráficos de alto desempenho)
- **[[cs|C#]]** (Unity)

---

## 🛠️ Ferramentas Comuns
- **Engines 3D:** [[Unity]], [[Unreal Engine]], [[Godot]]
- **APIs gráficas:** [[OpenGL]], [[Vulkan]], [[DirectX]], [[WebGL]], [[Metal]]
- **Renderização:** [[Blender]], [[Maya]], [[3ds Max]], [[Cycles]], [[Arnold]]
- **Modelagem:** [[Blender]], [[ZBrush]], [[Substance Painter]]
- **Visualização Científica:** [[Matplotlib 3D]], [[ParaView]], [[VTK]]
- **Simulação e Física:** [[NVIDIA PhysX]], [[Bullet]], [[Havok]]
- **Shader Editors:** [[ShaderToy]], [[Unity Shader Graph]], [[Unreal Material Editor]]

---

## ⏱️ Tempo de Dedicação
| Nível        | Tempo Médio |
|--------------|-------------|
| **Básico**   | 2 a 3 meses para fundamentos gráficos e uso de bibliotecas 2D/3D simples |
| **Intermediário** | 6 a 9 meses com foco em OpenGL, modelagem de cenas, iluminação e animações |
| **Avançado** | 1 a 2 anos para domínio de shaders, renderização realista, ray tracing e simulações

---

# 🖼️ Mapa de Estudo em Computação Gráfica

Este guia abrange os principais tópicos de **Computação Gráfica**, desde fundamentos até técnicas de renderização avançadas e tendências modernas como VR/AR e AI gráfica. Os tópicos estão divididos em níveis de domínio e conectados por notas interligadas no Obsidian.

---

## 🔹 Domínio Básico — Fundamentos e Representações

 1. [[Conceitos Fundamentais de Computação Gráfica]]
- [[O que é Computação Gráfica]]
- [[Áreas de aplicação da CG]]
- [[Pixel]], [[Imagem raster]], [[Imagem vetorial]]
- [[Resolução de imagem]], [[Profundidade de cor]]

 2. [[Sistemas de Representação Gráfica]]
- [[Coordenadas 2D e 3D]]
- [[Sistema de janelas e viewport]]
- [[Transformações geométricas 2D]]: [[Translação]], [[Rotação]], [[Escalonamento]]
- [[Transformações homogêneas e matrizes]]

 3. [[Modelagem e Primitivas Gráficas]]
- [[Modelagem geométrica]]
- [[Primitivas gráficas]]: [[Pontos]], [[Linhas]], [[Polígonos]]
- [[Curvas paramétricas]]: [[Bezier]], [[Splines]]

 4. [[Pipeline Gráfico Básico]]
- [[Etapas do pipeline gráfico]]
- [[Modelview Matrix]], [[Projection Matrix]], [[Viewport Matrix]]
- [[Transformações aplicadas na renderização]]

 5. [[Ferramentas Básicas de CG]]
- [[OpenGL]] (iniciação e modo imediato)
- [[Processing (framework criativo)]]
- [[Blender]] (modelagem e visualização básica)

---

## 🔸 Domínio Intermediário — Rasterização e Iluminação

 1. [[Rasterização e Preenchimento]]
- [[Algoritmo de Bresenham para linhas e círculos]]
- [[Scanline fill]] e [[preenchimento de polígonos convexos]]
- [[Z-buffer]], [[Depth testing]] e [[ordenação de profundidade]]

 2. [[Iluminação e Sombreamento]]
- [[Modelo de Phong]]
- [[Modelo de Lambert]]
- Componentes: [[ambiente]], [[difusa]], [[especular]]
- [[Técnicas de interpolação]]: [[Gouraud]], [[Phong shading]]

 3. [[Câmeras e Projeções]]
- [[Projeção ortográfica vs. perspectiva]]
- [[Matriz de projeção e clipping]]
- [[Parâmetros de câmera]]: [[posição]], [[foco]], [[campo de visão]]

 4. [[Texturização]]
- [[Mapeamento de textura em polígonos]]
- [[UV Mapping]]: definição de coordenadas
- [[Filtros de textura]]: [[bilinear]], [[trilinear]], [[mipmapping]]

 5. [[Ferramentas Intermediárias de CG]]
- [[OpenGL moderno]] com [[GLSL]]
- [[Shaders]]: vertex e fragment shaders
- [[Unity]]: introdução ao sistema de materiais e luzes

---

## 🔺 Domínio Avançado — Modelagem, Renderização e Realismo

 1. [[Modelagem 3D Avançada]]
- [[Malhas (meshes) e topologia]]
- [[Modelagem paramétrica e NURBS]]
- [[Boolean operations em sólidos]]
- [[Rigging e skinning]]: preparação para animação

 2. [[Renderização Realista]]
- [[Ray Tracing]]: reflexão, refração, sombras
- [[Path Tracing]]: amostragem de luzes realistas
- [[Global Illumination]]: luz indireta e radiosidade
- [[Ambient Occlusion]]: sombreamento suave

 3. [[Materiais e Sombras]]
- [[Shaders personalizados]]
- Técnicas: [[Normal Mapping]], [[Bump Mapping]], [[Displacement Mapping]]
- [[Shadow Mapping]], [[Shadow Volumes]], [[Soft Shadows]]

 4. [[Animação Gráfica]]
- [[Interpolação temporal]]: linear, spline
- [[Cinemática direta e inversa]]
- [[Sistemas de partículas]]: fumaça, explosão, chuva

 5. [[Ferramentas Avançadas de CG]]
- [[Blender]]: animações, física, simulação
- [[Unreal Engine]]: fotorrealismo, ray tracing em tempo real
- [[Three.js]]: visualização interativa com [[WebGL]]
- [[Vulkan API]]: renderização de baixo nível

---

## 🌐 Tendências e Tecnologias Emergentes

- **[[Realidade Virtual (VR)]]** e **[[Realidade Aumentada (AR)]]**: aplicações imersivas  
- **[[Renderização em tempo real com Ray Tracing]]**: RTX, Unreal Engine 5  
- **[[Computação Gráfica Móvel]]**: otimizações para dispositivos  
- **[[Geração procedural com IA]]**: terrenos, objetos, texturas  
- **[[Digital Twins e visualização industrial]]**  
- **[[WebGL e WebGPU]]**: CG na web com desempenho nativo  
- **[[Simulação física e fluídos]]**: partículas, água, fogo, fumaça  
---

## 🎯 Áreas de Especialização
 Possíveis Tópicos:
- [[Renderização em Tempo Real (Real-Time Rendering)]]
- [[Física e Simulação Visual]]
- [[Shaders e Computação em GPU]]
- [[Visualização Científica e Médica]]
- [[Realidade Virtual (VR) e Aumentada (AR)]]
- [[Geração Procedural de Conteúdo]]
- [[Visualização de Dados Complexos]]

 Profissões Associadas:
- [[Engenheiro de Renderização]]
- [[Desenvolvedor de Engines Gráficas]]
- [[Artista Técnico 3D]]
- [[Desenvolvedor de Jogos 3D]]
- [[Pesquisador em Visualização Computacional]]
- [[Especialista em Realidade Aumentada/Virtual]]

---
