# Garagem Aleatória

Site estático para sortear modelos de automóveis que já passaram pelo mercado brasileiro.

## Arquivos
- `index.html`: site completo (HTML, CSS e JavaScript).
- `cars.json`: catálogo inicial com 266 modelos.

## Como testar
A maneira mais simples é publicar no GitHub Pages ou Netlify. Para testar localmente, abra um terminal nesta pasta e execute:

```bash
python -m http.server 8000
```

Depois acesse http://localhost:8000.

Não abra `index.html` diretamente por `file://`, pois o navegador pode bloquear o carregamento de `cars.json`.

## Publicar gratuitamente no GitHub Pages
1. Crie uma conta em https://github.com, se ainda não tiver.
2. Crie um repositório público chamado `garagem-aleatoria`.
3. Envie `index.html` e `cars.json` para a raiz do repositório.
4. Entre em Settings → Pages.
5. Em Build and deployment, selecione Deploy from a branch, escolha `main` e `/ (root)`, e salve.
6. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/garagem-aleatoria/`.

## Imagens
O site tenta localizar fotografias no Wikimedia Commons pela API pública, com base na marca e no modelo sorteado. É necessário estar conectado à internet. A busca é ilustrativa: pode retornar uma foto de outra geração/versão, ou não encontrar imagem. Se não encontrar, aparece um cartão de fallback.

## Importante sobre o catálogo
O catálogo é uma seleção inicial de 266 modelos conhecidos, não um inventário exaustivo de todos os modelos já comercializados no Brasil. Os anos são aproximados e podem variar conforme a versão, importação e início efetivo das vendas. O número de modelos históricos não possui uma contagem oficial única, pois depende de como se definem modelo, geração, versão, importação independente e comercialização oficial.

## Como acrescentar modelos
Edite `cars.json` e acrescente objetos seguindo este formato:

```json
{
  "id": 267,
  "brand": "Marca",
  "model": "Modelo",
  "year": 2024,
  "country": "País de origem",
  "type": "Categoria"
}
```
Use um `id` numérico único.
