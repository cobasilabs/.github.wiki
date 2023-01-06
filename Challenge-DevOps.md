# Challenge DevOps

Esta é a etapa para avaliar o conhecimento do candidato para uma vaga de DevOps para [Cobasi](https://www.cobasi.com.br/).

## Requisitos
A partir do [create-react-app](https://create-react-app.dev), criar uma aplicação buildada e conteinerizada no Kubernetes que usa váriavel de ambiente.
Deve-se usar o Custom Template chamado "@cobasi/cra-template-challenge".

As ENVs necessárias durante o Build da aplicação são:
```
NODE_ENV=production
REACT_APP_COBASI=true
```

1. Usar a última versão compatível do NodeJS;
2. Criar o Dockerfile;
3. Criar os YAMLs do Kubernetes;
4. Versionar os arquivos auxiliares;
5. Lançar uma tag das alterações;
6. Realizar a subida usando o [Minikube](https://minikube.sigs.k8s.io/docs/start/);
7. Documentar versões utilizadas e o requisito #6 com imagens;

## FAQ
### Não sei JavaScript/Node/React/TemplatesCRA, como faço?
Não é necessário modificar o código. A [documentação do create-react-app](https://create-react-app.dev/docs/getting-started) ajuda na obtenção do código pronto e em como rodar o template, tanto em modo Dev, quanto Build de produção. Para usar o template, a string "@cobasi/cra-template-challenge" acessa a aplicação correta.

### Não consegui rodar os comandos, o que faço?
Sugerimos tentar utilizar um sistema em Máquina Virtual, caso necessite, para uma instalação limpa das dependências. Docker também é possível.

### Como precisa ser estruturado o YAML/Dockerfile?
Não há padrão. A solução não necessariamente precisa ser feita da forma que fazemos na Cobasi. Caso existam peculiaridades, devem ser anotadas como parte do requisito #7.

### Travei! O que faço?
Nos avise, através da consultoria. No dia-a-dia, é mais importante a sinalização de que houve um problema do que o tempo gasto em becos-sem-saída. Isso vale para o desafio também.

## Boa sorte!
