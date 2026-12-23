# Portal COOPSINTRA

Portal interno da Cooperativa Agrícola de Sintra. Centraliza o acesso às ferramentas digitais da cooperativa e encaminha os utilizadores para os módulos adequados ao seu perfil.

- **Portal publicado:** https://ewertonrezende-star.github.io/portalcoop/
- **Endereço pretendido no domínio institucional:** https://coopsintra.pt/portal
- **Repositório:** https://github.com/ewertonrezende-star/portalcoop
- **Branch de publicação:** `main`

## Objetivo

Disponibilizar uma entrada única para a Central/Compras e para as lojas, mantendo os módulos de gestão separados e permitindo que cada perfil veja apenas as opções que lhe dizem respeito.

## Módulos e acessos

O portal funciona como ponto central de navegação para:

- **Mapa Geral** — mapa de stock e necessidades por loja.
- **Mapa Cereais e Rações / Mapa Stock** — mapa dedicado a essa área.
- **Gerar Encomenda** — consolidação de encomendas por fornecedor, reservado à Central/Compras.
- **Outras ferramentas internas** — apresentadas conforme a configuração e as permissões do portal.
- **E-mail COOPSINTRA** — atalho para o webmail institucional.

A autorização efetiva deve ser aplicada pelos mecanismos de autenticação e pelas permissões dos serviços de cada módulo; esconder um botão no ecrã não é, por si só, uma medida de segurança.

## Aplicações relacionadas

| Projeto | Repositório | Aplicação |
| --- | --- | --- |
| Mapa Geral | [Mapa-Geral](https://github.com/ewertonrezende-star/Mapa-Geral) | [Abrir](https://ewertonrezende-star.github.io/Mapa-Geral/) |
| Mapa Cereais e Rações / Mapa Stock | [coopsintra](https://github.com/ewertonrezende-star/coopsintra) | [Abrir](https://ewertonrezende-star.github.io/coopsintra/) |
| Gerar Encomenda | [gerar-encomenda](https://github.com/ewertonrezende-star/gerar-encomenda) | [Abrir](https://ewertonrezende-star.github.io/gerar-encomenda/?origem=central) |
| Inventário | [inventario](https://github.com/ewertonrezende-star/inventario) | [Abrir](https://ewertonrezende-star.github.io/inventario/) |
| Recursos Humanos | [rh-coopsintra](https://github.com/ewertonrezende-star/rh-coopsintra) | [Abrir](https://ewertonrezende-star.github.io/rh-coopsintra/) |
| Dashboard de Vendas | [dashboard-vendas](https://github.com/ewertonrezende-star/dashboard-vendas) | [Abrir](https://ewertonrezende-star.github.io/dashboard-vendas/) |

## Tecnologia

- HTML5, CSS3 e JavaScript.
- Supabase JS v2 para a integração de autenticação e serviços configurados.
- GitHub Pages para alojamento da versão estática.
- Aplicação concentrada em `index.html`, sem processo de compilação no estado atual.

## Publicação

O GitHub Pages publica a branch `main` a partir da raiz do repositório. Não é necessário gerar uma pasta `dist`.

O endereço `https://coopsintra.pt/portal` é o destino pretendido para alojamento no domínio institucional. A sua disponibilização depende da configuração de alojamento/encaminhamento no servidor; publicar no GitHub Pages não altera automaticamente o WordPress nem o alojamento de `coopsintra.pt`.

## Segurança

- Nunca guardar passwords, tokens, chaves privadas ou credenciais de email no repositório.
- Utilizar apenas chaves públicas no frontend e proteger os dados com RLS e regras de autorização no backend.
- Não colocar credenciais em parâmetros de URL.
- O atalho de webmail abre o serviço em https://mail.coopsintra.pt; não representa autenticação automática (SSO).
- Testar os acessos Central e Loja depois de alterações na navegação ou autenticação.

## Manutenção

Preservar o tema visual existente e os fluxos já utilizados. O Portal Coop é a camada de entrada: alterações nos módulos devem ser feitas nos respetivos repositórios, sem copiar ou fundir aplicações independentes dentro deste projeto.
