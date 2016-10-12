
# Web Starter Kit

## Feito por: 

![](https://github.com/gleisonsdm/Web-Starter-Kit/blob/master/Figura%200%20(capa).png)


##Resumo:

	Uma ferramenta que facilite o desenvolvimento web, não sendo um framework mas sim auxiliando o desenvolvimento de software em um ambiente web, onde conseguir compreender as tarefas do servidor pode ser complexo dadas as demandas dos cliente. Com estes e outros propósitos, a ferramenta Web Starter Kit do Google permite programar de forma simples e eficiente, utilizando-se desde estilos de páginas padronizados a até atualização automática (dispensando o tradicional f5) e permitir o uso de ferramentas de compatibilidade com diversos navegadores / dispositivos.


##Conteúdo:

1. Descrição 
2. Principais features 
3. Objetivo 
4. Pré-requisitos 
5. Instalação 
6. Linguagens de Programação 
7. Equipe de desenvolvimento 
8. Descrição da evolução do sistema 
9. Frameworks 
10. Ferramentas 
11. Módulos 
12. Padrões de Projeto 
13. Arquitetura 
14. Referências


##1. Descrição:

	Web Starter Kit é um ponto de partida para o desenvolvimento web multi-screen. Ela engloba recomendações para a construção de uma experiência que pode ser utilizado em vários dispositivos. 

	O lançamento do Web Starter Kit do Google trouxe uma série de templates e ferramentas que focam na problemas de performance de e  desenvolvimento multi-screen. O Google, então, através dessa ferramenta, possibilita uma otimização da performance de aplicativos web. 

	Como um produto do Google, a ferramenta permite simplificar processos os executados por seus usuários para obter resultados de qualidade, neste caso criar um código web de forma simples explorando funcionalidades que agregam valor ao projeto. 

	O Web Starter Kit é inspirado no HTML5 Boilerplate e Yeoman, a partir da combinação de algumas funcionalidades e recursos dessas ferramentas. O Web Starter Kit vem com modelos básicos, que são otimizados tanto para velocidade quanto para múltiplos dispositivos. 

	Além disso, ele engloba um conjunto de ferramentas para facilitar o desenvolvimento, incluindo ferramentas de teste sincronizado, recarregador automático de navegadores (live reloader), analisador de JavaScript, compilador de Sass, minizador CSS e um otimizador de imagens. Assim como o Yeoman, essas ferramentas vem pré-configuradas, então, podemos começar o desenvolvimento sem gastar tempo, tendo de configurá-las. 


##2. Principais features 

###2.1. Ferramentas 

	Abaixo, algumas features são descritas, desta forma, é possível compreender melhor as funcionalidades do sistema.
Responsive Boilerplate : 

	a. É uma ferramenta responsável por utilizar um poderoso template de HTML, que permite ao usuário criar interfaces de design mais avançadas. 

	b. Suporte SSAS : O suporte a SSAS permite utilizar SSAS em CSS com facilidade, podendo se até criar variáveis. Para produzir se pode executar ' gulp serve' ou 'gulp' . 

	c. Otimização de Desempenho : Permite reduzir e concatenar Javascript, CSS, HTML e imagens para ajudar a manter sua página enxuta, ou seja, blocos de código modularizados e de tamanho suficiente para outros desenvolvedores o compreenderem. Executar 'gulp' para criar uma versão otimizada do seu projeto (to / dist). 

	d. Código Linting :  Permite ao usuário executar um programa que irá analisar o código procurando por erros em potencial. JavaScript linting código é feito usando ESLint - uma ferramenta linter conectável para identificar e relatar sobre os padrões em JavaScript. Web Starter Kit usa ESLint com eslint-config-google, que tenta seguir o guia de estilo do Google para JavaScript. 

	e. ES2015 via Babel 6.0 : Suporte adicional ES2015 que utiliza Babel. É possível ativá-lo removendo a linha "only": "gulpfile.babel.js" do arquivo .babelrc. Desta forma, é possível compilar um código e gerar um outro código com suporte para ES5, o que promove o suporte a um determinado navegador. 

	f. Built-in HTTP Server : É um servidor que permite visualizar seu site localmente enquanto você desenvolve, proporcionando o desenvolvimento interativo. 

	g. Live Browser Reloading : Permite recarregar o navegador e visualizar modificações a qualquer momento em que o código foi editado, sem a necessidade de instalar extensões no navegador. 

	h. Cross-device Synchronization : Permite recarregar automaticamente, sincronizar cliques e scrolls da forma mais adequada ao seu projeto. É necessário executar o comando 'gule server' e abrir o IP fornecido em outros dispositivos na sua rede. 

	i. Suporte Offline : Utilizando sw-precache, é possível utilizar um serviço de suporte offline quando o destino é um endereço HTTPS. Esta opção facilita o acesso a suporte, tornando-o simples e eficiente. 

	j. PageSpeed Insights : Permite se calcular e utilizar métricas para demonstrar como se dará a execução do site em um ambiente mobile ou desktop.


###2.2. Guia para Estilização Básica 

	O Web Starter Kit provê um Guia de Estilos para auxiliar o desenvolver a começar o seu projeto, já que é construído a partir dos estilos dos elementos e componentes mais comuns, como tipografia, botões, links, tabelas, ícones e grades (grid). 

	O Guia de Estilos pode ser encontrado no diretório app/styleguide e está interconectado às folhas de estilos. Dessa forma, podemos ver o Guia de Estilos evoluindo de acordo com que as folhas de estilos são atualizadas. 

![](https://github.com/gleisonsdm/Web-Starter-Kit/blob/master/Imagem%201%20-%20%C3%8Dcones%20de%20Destaque%20no%20Guia%20de%20Estilos%20do%20Web%20Starter%20Kit.png)


##3. Objetivo 

	A ferramenta Web Starter Kit foi criada pela Google com o objetivo de proporcionar ao programador desenvolvimento de software voltado para um ambiente web de forma mais simples. O sistema é especialmente voltado a profissionais recém chegados a indústria. 

	Esta ferramenta permite explorar funcionalidades presentes em diversos dispositivos e ambientes de execução, visando assim facilitar ao programador o acesso a funcionalidades que não estão disponíveis de forma trivial. 

	Explorar funcionalidades de diferentes dispositivos no projeto permite aos desenvolvedores agregar valor e qualidade, sendo este um objetivo importante, permitir ao programador criar códigos legíveis e de fácil compreensão mesmo este código sendo utilizado em uma aplicação complexa.
