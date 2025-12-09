# ANÁLISE COMPLETA DE GRÁFICOS - LIBUNITY.C
## Painel de Otimização para Melhor Performance (FPS)

---

## 📊 MAPA DE ENDEREÇOS E FUNÇÕES RESPONSÁVEIS POR GRÁFICOS

### 1. **RENDERIZAÇÃO PRINCIPAL**

#### Função RenderLoopDevice (Ciclo Principal de Renderização)
```
Endereço: 0x12FF938 (unk_12FF938)
Função: sub_4C2E4E
Descrição: Gerencia o loop idle de renderização
Linha: 155193
Importância: CRÍTICA - Controla quando o renderizador renderiza
```

---

### 2. **RENDERIZADORES INTERMEDIÁRIOS**

#### MeshIntermediateRenderer (Renderização de Malhas)
```
Endereço: 0x12ED830 (off_12ED830)
Função: sub_474296
Linha: 711188
Descrição: Renderizador intermediário de meshes
Importância: ALTA - Responsável por desenhar meshes na tela
```

#### InstancedMeshIntermediateRenderer (Renderização Instanciada)
```
Endereço: 0x12EC7AC (off_12EC7AC[0])
Função: sub_474296
Linha: 504156
Descrição: Renderiza múltiplas instâncias de meshes
Importância: ALTA - Otimiza renderização de múltiplos objetos idênticos
```

#### IndirectMeshIntermediateRenderer (Renderização Indireta)
```
Endereço: 0x12EC7B0 (off_12EC7B0)
Função: sub_474296
Linha: 504602
Descrição: Renderização indireta via buffers
Importância: ALTA - Reduz draw calls
```

---

### 3. **FUNÇÕES DE RENDERIZAÇÃO POR TIPO**

#### Sprite Rendering (Renderização de Sprites)
```
Endereço: 0x1318000 (dword_1318000)
Função: sub_475948
Descrição: SpriteIDGenerator
Linha: 167191
Importância: MÉDIA - Para gráficos 2D
```

#### ParticleSystemRenderer (Renderização de Partículas)
```
Endereço: 0x12EB4AC (off_12EB4AC)
Descrição: Responsável por renderizar sistemas de partículas
Linha: 133029
Importância: MÉDIA/ALTA - Afeta performance com muitas partículas
```

#### TrailRenderer (Renderização de Trilhas)
```
Funções (padrão UnityEngine.TrailRenderer):
- get_time / set_time (0x366AF0, 0x366B6F)
- get_startWidth / set_startWidth (0x366BF5, 0x366C8B)
- get_endWidth / set_endWidth (0x366D37, 0x366DD2)
- get_widthMultiplier / set_widthMultiplier (0x366E74, 0x366EF6)
- get_alignment / set_alignment (0x367CC6, 0x367D4B)
Linha: 774583+
Importância: MÉDIA - Afeta trilhas de movimento
```

---

### 4. **RENDERIZAÇÃO DE CÂMERA**

#### Camera Rendering Path
```
Propriedade: m_RenderingPath
Tipo: Enum (Forward/Deferred)
Línha: 704310
Endereço buffer: a1 + 244
Importância: CRÍTICA - Define a qualidade de renderização
```

#### Target Texture (Render Texture)
```
Endereço: a1 + 193
Propriedade: m_TargetTexture
Função: sub_3E384C / sub_3E43B6
Linhas: 376238, 704313
Importância: ALTA - Para efeitos pós-processamento
```

#### LOD (Level of Detail) - Otimização por Distância
```
Endereço: dword_12FF820 (unity_LODFade)
Endereço Array: dword_12FF824 (unity_LODFadeArray)
Linhas: 154973, 154975
Importância: CRÍTICA - Reduz polígonos conforme distância
```

---

### 5. **ILUMINAÇÃO E SHADOWS**

#### Shadow Bias (Sombras)
```
Propriedade: m_ShadowBias
Tipo: float
Linhas: 195020, 195571
Endereço: a1 + 400
Importância: ALTA - Afeta qualidade de sombras
```

#### Shadow Map Texture
```
Endereço: 0x13019E8 (dword_13019E8)
Endereço: 0x1301B98 (dword_1301B98)
Endereço: 0x1301BBC (dword_1301BBC)
Função: sub_48EF20
Linhas: 155751, 155861, 155879
Importância: ALTA - Controla qualidade das sombras
```

#### Light Textures
```
_LightTexture0: 0x1301924, 0x13019D8, 0x1301B94
_LightTextureB0: 0x1301B90
_LightBuffer: 0x13019DC, 0x1301BA8
_LightPos/Dir/Color: Controlam iluminação dinâmica
Linhas: 155672+
Importância: ALTA - Afeta cálculos de luz
```

#### Lightmap
```
unity_Lightmap_HDR: 0x1301B88
unity_DynamicLightmap_HDR: 0x1301B8C
unity_LightmapST: 0x12FF8D0
unity_DynamicLightmapST: 0x12FF8E0
Linhas: 155050-155879
Importância: MÉDIA - Lightmaps estáticas
```

---

### 6. **TEXTURAS E MATERIAIS**

#### Material System
```
Endereço: PPtr<Material>
Linhas: 128729, 128764, 128797, 128829, 128859
Descrição: Sistema de propriedades de materiais
Importância: ALTA - Define aparência visual
```

#### Default Material
```
Endereço: 0x12D266C (off_12D22B8)
Nome: "Default-Material.mat"
Linha: 128631
Importância: MÉDIA - Material padrão do render
```

#### Texture Properties
```
m_NonModifiableTextures: a1 + 760
m_DefTexture: a1 + 92
_TextureName: a1 + 223
Funções: sub_3E384C, sub_3E43B6
Linhas: 256784, 257135, 257462
Importância: ALTA - Controla texturas usadas
```

#### Texture Quality (Resolution)
```
_CameraDepthTexture: 0x1302B10
_CameraDepthNormalsTexture: 0x1302B14
_GrabTexture: 0x130C0F4
Linhas: 156386-156394, 162185
Importância: MUITO ALTA - Afeta diretamente FPS
```

---

### 7. **CÂMERA E FRAMEBUFFER**

#### Camera Depth Textures
```
_CameraDepthTexture: 0x1302B10
_CameraDepthNormalsTexture: 0x1302B14
_LastCameraDepthTexture: 0x1302B1C
_LastCameraDepthNormalsTexture: 0x1302B20
Linhas: 156386-156394
Importância: MUITO ALTA - Usadas para efeitos
```

#### GBuffer Textures (Deferred Rendering)
```
_CameraGBufferTexture0: 0x1301A00
_CameraGBufferTexture1: 0x1301A04
_CameraGBufferTexture2: 0x1301A08
_CameraGBufferTexture3: 0x1301A0C
_CameraGBufferTexture4: 0x1301A10
Linhas: 155763-155771
Importância: MUITO ALTA - Para renderização deferred
```

---

### 8. **QUALITY SETTINGS**

#### Wind Quality (Terreno)
```
_WindQuality: 0x1351568, 0x1351578
Função: sub_48EF20
Linhas: 169337, 169343
Importância: MÉDIA - Afeta animação de terreno
```

#### High Quality Curve
```
Propriedade: m_UseHighQualityCurve
Linhas: 317737, 320311
Importância: MÉDIA - Curvas suaves vs rápidas
```

#### Rendering Quality
```
Propriedade: renderingPath
Valores: Forward (rápido), Deferred (qualidade)
Importância: CRÍTICA - Define pipeline de renderização
```

---

### 9. **MESH E GEOMETRY**

#### Mesh System
```
Endereço: PPtr<Mesh>
Propriedades: m_Mesh, m_Mesh1, m_Mesh2, m_Mesh3
Linhas: 195091-195127, 567193
Importância: ALTA - Define geometria a renderizar
```

#### Mesh Compression
```
Propriedade: m_MeshCompression
Linhas: 567908, 568819
Importância: ALTA - Reduz tamanho de memória
```

#### Sub-Meshes
```
Propriedade: m_SubMeshes
Função: sub_3E384C
Linha: 567868
Importância: ALTA - Materiais por submesh
```

---

### 10. **PROFILER E PERFORMANCE**

#### Frame Time
```
Endereço: 0x130B314 (unk_130B314)
Função: sub_4C2E4E
Linha: 161847
Descrição: Tempo de frame
Importância: CRÍTICA - Monitorar FPS
```

#### GPU Samples
```
Endereço: 0x1371300 (unk_1371300)
Função: sub_4C2E4E
Linha: 175500
Descrição: Coleta estatísticas GPU
Importância: ALTA - Performance análise
```

#### Profiler Stats
```
Profiler.CollectGlobalStats: 161851
Profiler.CollectAudioStats: 161852
GC.Collect: 161590
Importância: MÉDIA - Diagnóstico
```

---

## 🎮 PAINEL DE OTIMIZAÇÃO - PRINCIPAIS AJUSTES

### **TIER 1: IMPACTO MÁXIMO (COMEÇAR AQUI)**

1. **Rendering Path** (Linha 704310)
   - Mudar de Deferred para Forward
   - Reduz processamento de luz

2. **LOD Settings** (Linhas 154973, 154975)
   - Aumentar fadeDistance
   - Reduzir polígonos com distância

3. **Shadow Quality** (Linhas 155751, 155861)
   - Desabilitar sombras em distância
   - Reduzir resolução de shadow maps

4. **Camera Texture Resolution** (Linhas 156386-156394)
   - Reduzir _CameraDepthTexture
   - Usar meia resolução se possível

### **TIER 2: IMPACTO ALTO**

5. **Particle System** (Linha 133029)
   - Limitar número de partículas ativas
   - Reduzir atualização de frequência

6. **Trail Renderer** (Linhas 774583+)
   - Aumentar minVertexDistance
   - Reduzir positionCount

7. **Material Quality** (Linhas 256784-257462)
   - Usar shaders mais simples
   - Desabilitar features não usadas

### **TIER 3: IMPACTO MÉDIO**

8. **Mesh Settings** (Linhas 567908, 568819)
   - Comprimir meshes agressivamente
   - Usar LOD meshes

9. **Lightmap Settings** (Linhas 155050-155879)
   - Usar lightmaps estáticas
   - Reduzir dynamic lightmaps

10. **Post-Processing** (Linhas 376238+)
    - Desabilitar efeitos caros
    - Usar lower quality textures

---

## 📋 ESTRUTURA DE FUNÇÃO PRINCIPAL

```
RENDERLOOP (4C2E4E)
  ├── Frame Start
  ├── RenderLoopDevice.Idle (12FF938)
  ├── MeshIntermediateRenderer (12ED830)
  ├── InstancedMeshIntermediateRenderer (12EC7AC)
  ├── ParticleSystemRenderer (12EB4AC)
  ├── Camera Rendering
  │   ├── Shadow Pass
  │   ├── GBuffer Pass (Deferred) ou Forward Pass
  │   ├── Light Pass
  │   └── Post-Process
  └── Frame End (FrameTime - 130B314)
```

---

## 💾 MAPA DE MEMÓRIA CRÍTICO

```
GPU RESOURCES:
0x12FF820 (unity_LODFade) ──────────── Level of Detail
0x1301924 (_LightTexture0) ────────── Light Texture
0x13019E8 (_ShadowMapTexture) ──────── Shadow Map
0x1301A00-A10 (_CameraGBuffer*) ────── GBuffer Textures
0x1302B10 (_CameraDepthTexture) ───── Depth Texture
0x130C0F4 (_GrabTexture) ──────────── Post-Process Grab

RENDER SYSTEMS:
0x12ED830 (MeshRenderer) ──────────── Main Mesh Rendering
0x12EC7AC (InstancedMesh) ────────── Instanced Rendering
0x12EC7B0 (IndirectMesh) ────────── Indirect Rendering
0x12EB4AC (ParticleRenderer) ──────── Particle System
0x1318000 (SpriteIDGenerator) ───── Sprite Rendering

PROFILING:
0x130B314 (FrameTime) ────────────── Frame Performance
0x1371300 (GPUSamples) ────────────── GPU Metrics
0x12FF938 (RenderLoopDevice) ─────── Main Render Loop
```

---

## 🔧 FUNÇÕES CRÍTICAS PARA PATCHING

| Função | Endereço | Linha | Ação de Otimização |
|--------|----------|-------|-------------------|
| sub_4C2E4E | 0x4C2E4E | 1049436 | Controlar frequência de render |
| sub_474296 | 0x474296 | 504156+ | Limitar draw calls |
| sub_48EF20 | 0x48EF20 | 154973+ | Modificar qualidade de shader |
| sub_3E384C | 0x3E384C | 256784+ | Ajustar propriedades de textura |
| sub_3E43B6 | 0x3E43B6 | 261028+ | Ler/Escrever configurações |

---

## ⚠️ RECOMENDAÇÕES FINAIS

**Para melhor FPS com gráficos ainda bons:**

1. ✅ Usar Forward Rendering (não Deferred)
2. ✅ Ativar LOD agressivo
3. ✅ Reduzir shadow quality
4. ✅ Usar instanced rendering
5. ✅ Comprimir texturas em potência de 2
6. ✅ Desabilitar post-processing caro
7. ✅ Limitar partículas ativas
8. ✅ Usar lightmaps estáticas

---

**Arquivo gerado para análise de otimização de gráficos em libunity.c**
