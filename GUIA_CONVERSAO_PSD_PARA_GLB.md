# Guia Completo: PSD → GLB

## 🎯 Objetivo
Converter suas 6 imagens PSD de camisas em modelos 3D GLB para o visualizador.

## 📋 Suas Imagens PSD
- `azul ceu 3D.psd`
- `camisa amarela 3D.psd` 
- `camisa azul 3D.psd`
- `camisa branca 3D.psd`
- `camisa de ed-fisica branca.psd`
- `camisa verde 3D.psd`

## 🛠️ Método 1: Blender (Gratuito - Recomendado)

### Passo a Passo Detalhado:

#### 1. **Preparação**
```bash
# 1. Baixe o Blender
https://www.blender.org/download/

# 2. Exporte suas PSDs como PNG no Photoshop
# - Abra cada PSD
# - File > Export > Export As > PNG
# - Salve com transparência se necessário
```

#### 2. **Criando o Modelo Base**
```
1. Abra o Blender
2. Delete o cubo padrão (X > Delete)
3. Add > Mesh > Cube
4. Tab (Edit Mode)
5. S > Z > 0.1 (achatar para formato de camisa)
6. S > Y > 1.2 (alongar)
7. Tab (Object Mode)
```

#### 3. **Aplicando Textura**
```
1. Selecione o objeto
2. Shading workspace (topo)
3. New Material
4. Add > Texture > Image Texture
5. Open > selecione sua PNG
6. Conecte Color ao Base Color
```

#### 4. **Exportando GLB**
```
1. File > Export > glTF 2.0 (.glb/.gltf)
2. Selecione GLB format
3. Nome: camisa-[cor].glb
4. Export glTF 2.0
```

## 🌐 Método 2: Spline.design (Online - Mais Fácil)

### Passo a Passo:
```
1. Acesse: https://spline.design
2. Create New Project
3. Add > 3D > Box
4. Redimensione para formato de camisa
5. Materials > Add Image > Upload sua PNG
6. Export > GLB
```

## 🎨 Método 3: Vectary (Online)

### Passo a Passo:
```
1. Acesse: https://www.vectary.com
2. Create New > 3D Design
3. Add Cube > Reshape para camisa
4. Materials > Upload sua textura PNG
5. Export > GLB
```

## 📁 Estrutura Final Esperada

Após conversão, você terá:
```
public/models/
├── camisa-azul-ceu.glb
├── camisa-amarela.glb
├── camisa-azul.glb
├── camisa-branca.glb
├── camisa-ed-fisica.glb
└── camisa-verde.glb
```

## ⚡ Conversão Rápida (Recomendação)

**Para resultados rápidos, use Spline.design:**
1. É gratuito e funciona no navegador
2. Interface intuitiva
3. Export direto para GLB
4. Não precisa instalar nada

## 🎯 Próximos Passos

Depois de converter:
1. Coloque os GLBs na pasta `public/models/`
2. Me avise que terminou
3. Eu atualizo o código para usar os modelos reais
4. Testamos juntos o resultado

## 💡 Dicas Importantes

- **Tamanho**: Mantenha GLBs < 5MB cada
- **Qualidade**: Use texturas 1024x1024 ou 512x512
- **Nomes**: Use exatamente os nomes que especifiquei
- **Teste**: Visualize cada GLB antes de usar

## 🆘 Precisa de Ajuda?

Se tiver dificuldades:
1. Posso criar um tutorial em vídeo
2. Posso recomendar freelancers especializados
3. Posso ajustar o código para diferentes formatos