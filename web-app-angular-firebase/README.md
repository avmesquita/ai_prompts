\# WEB APP ANGULAR FIREBASE



\## DESCRIPTION



WEB APP ANGULAR FIREBASE PROMPT TEMPLATE WITH CLAUDE AI



\## PROMPT 



A arquitetura deve ser um aplicativo angular 20 com suporte a Firbase com FireStore com todos os eventos do usuários capturado pelo Google Analytics, totalmente modular, não standalone, com schematics para nomenclatura longa de components, modules e services. Já criar um JwtInterceptor para o sistema de autenticação com refresh token (

&nbsp; token: {

&nbsp;    accessToken: string,

&nbsp;    refreshToken: { 

&nbsp;       username: string, 

&nbsp;       token: string,

&nbsp;       expirationDate: DateTimeUtc 

&nbsp;    };

&nbsp;    tokenType: string = "bearer",

&nbsp;    expiresIn: number

&nbsp;  }

). Requisito obrigatório é o uso do ngrx e práticas com o uso de BehaviorSubject. 



Vamos criar testes para todos os componentes para termos um cenário sempre com garantia de qualidade. Temos que garantir que o possamos usar o modo escuro de tela, totalmente configurável pelo usuário. Usuários existem o 'default' e o 'admin'.



Criar um modulo para usar Angular Material e um para usar o primeng, carregando-os de um module CoreModule. Criar alguns componentes bases como a home com um HomeComponent como um menu sidebar, componente TermosDeUso, componente PoliticaDePrivacidade. 



Componentes que tenham grid vamos dar preferencia para os grids de dados do modulo ngprime, assim como componentes de tabs que possuem ativação automática e redesenho de tela. Componentes de grids deverão usar paginação. Componentes gerais devem usar layout padrão que contenha cor laranja como base no estilo Angular Material. Os componentes como formulários devem usar os componentes da ngprime.



Vamos criar um sistema de autenticação com um LoginComponent, um ForgotPasswordComponent. Vamos criar um UserListComponent e um UserDetailComponent. O UserDetailComponent deve também ter alguma rota a partir de nossa própria conta, quando logado, com autenticação usando Firebase e armazenando as entidades em FireStore. Na tela de autenticação precisaremos ter uma opção para armazenar local no momento do login, para auto-preenchimento quando o usuário retornar.



O componente LoginComponent deve ter um layout fullscreen responsivo com duas colunas. A primeira com as opções e campos e a segunda com uma imagem a ser parametrizada. A proporção das colunas deve ser pelo menos com a coluna da imagem a ocupar entre 60 e 70% da tela, o que achar melhor.



Os componentes TermosDeUso devem ter uma titulo e o texto já usando um texto genérico. Faça o mesmo para o componente PoliticaDePrivacidade.



O aplicativo deve ser progressivo e usar o ngx-translate como componente base de configuração, em português como língua padrão, inglês, espanhol, francês e alemão. Se possível, identificar a origem do usuário e carregar a linguagem fornecida pelo navegador.



Agora que já temos uma base, vamos implementar uma loja virtual em uma nova rota "/shop" com um ShopModule em lazy loading que mostre um HomeComponent estilo  com um menu horizontal no topo da tela, com ícones nos links e possibilidade de submenu. Antes do menu, não esquecer de usar o logo da nstech que está disponível na pagina da empresa em "https://nstech.com.br/". Abaixo do menu, um carrossel de produtos de boa algura e abaixo do carrossel uma grid de cards que mostram fotos de produtos em promoção com informações básicas e qual foi a promoção, ou seja, quanto era o preço e quanto é agora. Temos que pensar em componentes de Checkout, Produtos Favoritos, Pagamento com uso de pix, paypal ou striped. Com striped agora podemos ter dois tipos de produtos, os produtos físicos e os produtos de subscrição.



Deve haver uma tela para edição de produtos e uma tela para que cada usuário possa editar sua lista de produtos favoritos com listagens sempre paginadas.



Devemos usar criptografia em 2048 para os dados sensíveis de acordo com as praticas de proteção de dados e senhas.



O aplicativo deve ser um PWA com um ícone favicon que contenha uma imagem escrito nstech. Implementar notificações em tempo real apos mudanças na tabela de notificacoes do firestore. as notificações dever ser dos tipos "general", onde todos os usuários recebem, e "user", com designação de usuário permitido para ler, permitindo uma comunicação direta com o usuário.



Todas as operações de usuário devem ser registradas no firestore em uma coleção propria com uma tela de consulta para os usuários de perfil 'admin'.



Não esqueça de configura o Dockerfile e o .dockerignore. 



No readme do projeto, detalhe tudo o que foi feito e de forma que carreguem de uma pasta documentação com readmes sequenciados pelos capitulos. Não esquecer das instruções de deploy para o firebase.



\## LICENSE



GNU 3







