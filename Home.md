Welcome to the sciproj-doc wiki!
1. Visão geral

Introdução

A SciPROJ é a base de dados nacional que agrega registos de financiamento (nacionais e internacionais) que sustentam as atividades de ciência e tecnologia desenvolvidas em Portugal. Esta base de dados está acessível através de uma API REST para recolha de informação por parte de outras plataformas do ecosistema de ciência e tecnologia.

Base URL

São disponibilizados dois ambientes, um produtivo e outros de testes.

Produção: · https://api.ptcris.pt/ · https://api.ptcris.pt/docs/ (documentação swagger - Funding DB: Projects)

Testes (QA) · https://etl.ptcris.pt/docs/ · https://etl.ptcris.pt/docs/ (documentação swagger - Funding DB: Projects)

Versão

A versão disponibilizada é a v1.1


2. Acesso

A API da SciPROJ é pública e gratuita para todas as entidades do ecossistema PTCRIS e o seu acesso é efetuado através de credenciais fornecidas pela plataforma via método Basic Authentication. O pedido de credenciais de utilização do serviço é efetuado através do email ptcris@fccn.pt com a seguinte informação da entidade subscritora:

· Nome da entidade ou instituição requerente

· URL da entidade

· Perfil cliente: público ou privado

· Nome e email do responsável do serviço cliente

Após a receção das credenciais de acesso os integradores poderão efetuar o desenvolvimento da integração no ambiente de testes da API. O ambiente produtivo é