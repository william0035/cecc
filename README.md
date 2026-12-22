# Centro Espiritualista Chapéu de Couro — CECC

Protótipo demonstrativo do site institucional e do sistema de gestão da casa.

## Publicação no GitHub Pages

1. Abra **Settings** → **Pages** no GitHub.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`; clique em **Save**.
4. Aguarde a publicação indicada no painel do GitHub.

## Demonstração

- Site institucional, atividades, agenda pública, galeria e Instagram oficial.
- Portal: clique em **Acessar sistema** e escolha **Administrador**, **Diretoria** ou **Filhos da casa**.
- Administrador tem acesso às configurações; Diretoria tem acesso aos módulos de gestão, sem configurações; filhos veem apenas os registros associados ao usuário fictício e os avisos/programação da casa.
- Cadastro, edição e exclusão de registros de exemplo. Busca e exportação CSV para perfis administrativos.
- O editor do site altera o conteúdo no navegador atual, não publica mudanças para outros visitantes.
- O administrador pode restaurar os registros fictícios.

## Atenção: ambiente exclusivamente demonstrativo

Não insira dados reais ou senhas: o site é estático. As permissões são simuladas na interface e não constituem autenticação ou autorização de segurança. Os dados de exemplo ficam no armazenamento local do navegador e podem ser alterados por quem usa o próprio navegador. Uma versão real exigirá backend, autenticação, autorização no servidor, proteção dos dados, armazenamento seguro e backup.

As datas, pessoas e registros financeiros são fictícios. Os textos institucionais ainda precisam de validação da casa.

## Identidade visual

Inclua a logomarca aprovada em `assets/logo.png` e acrescente as fotografias oficiais autorizadas no diretório `assets/`. A galeria inicial fica reservada até receber as imagens oficiais.

## Arquivos

- `index.html` — entrada estática.
- `site.css` — design responsivo.
- `app.js` — navegação, papéis, dados demonstrativos, operações e filtros.
- `assets/` — arquivos de mídia autorizados.

Não há dependências de build; basta servir os arquivos estáticos.
