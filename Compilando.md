Nota: alguns comandos deverão ser executados como root. Não há problemas em executar a todos como usuário padrão e apenas os que retornarem erros como root.

Navegue até o diretório onde está o aplicativo.

Para compilar o projeto, o Gulp deve ser instalado.

   npm install -g gulp

Em seguida, basta executar:

   gulp

Caso apareça um erro do tipo "Cannot find module 'nome-do-módulo'", basta executar:

   npm install nome-do-modulo

Se o problema persiste, tente:

   npm install nome-do-modulo --save-dev

O arquivo compilado é enviado para a pasta "dist". Basta compactá-la.