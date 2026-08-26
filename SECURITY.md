# Política de Segurança

Este repositório não deve armazenar credenciais privadas, senhas, tokens administrativos ou dados sensíveis de clientes.

## Como relatar uma vulnerabilidade

Caso encontre uma falha, evite publicar detalhes exploráveis ou dados privados em issues públicas. Use os canais oficiais da InfoTech.io para contato privado com o responsável pelo projeto.

## Boas práticas adotadas

- Segredos e arquivos `.env` ficam fora do Git.
- Chaves administrativas nunca devem ser colocadas no frontend.
- Alterações devem ser testadas na branch `dev` antes da publicação no `main`.
- Dependências externas e integrações devem usar apenas as permissões necessárias.
- Dados enviados por formulários devem ser tratados como entrada não confiável.
