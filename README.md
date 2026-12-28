# Site da Kick-Start Engenharia

Site estático: HTML, CSS e JavaScript, sem instalação, banco de dados ou etapa de montagem.

## Como publicar

Envie todo o conteúdo desta pasta para a raiz da hospedagem, mantendo os nomes e as pastas. O servidor precisa aceitar leitura parcial de arquivos (HTTP Range), que já é o padrão nas hospedagens comuns, para o vídeo acompanhar a rolagem.

Para ver no próprio computador, abra o `index.html` no navegador.

## Antes de publicar no endereço oficial

1. Em `index.html`, apague a linha `<meta name="robots" content="noindex">`. Enquanto ela existir, o site não aparece no Google.
2. Confira os valores do vídeo, dos gráficos e dos desenhos. Eles são ilustrativos.
3. Envie uma mensagem de teste pelo formulário de contato.

## Conteúdo

| Caminho | O que é |
|---|---|
| `index.html` | página e textos |
| `css/site.css` | aparência |
| `js/` | abertura, vídeo pela rolagem, gráficos, menu e formulário |
| `img/` | imagens e logotipo |
| `video/` | filme na versão deitada (computador) e em pé (celular) |
| `fonts/` | fonte Roboto |

O formulário envia pelo Web3Forms. O e-mail que recebe as mensagens está ligado ao campo `access_key`, em `index.html`.

## Créditos que precisam continuar no rodapé

Automóvel: [Tesla 2018 Model 3](https://sketchfab.com/3d-models/5ef9b845aaf44203b6d04e2c677e444f), de Ameer Studio, licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br), modificado.
