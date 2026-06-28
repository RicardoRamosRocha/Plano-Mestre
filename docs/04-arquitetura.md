# Arquitetura

O Plano Mestre será organizado com separação clara de responsabilidades, permitindo evolução gradual do MVP para uma plataforma SaaS escalável.

## Domain

A camada Domain concentrará as regras centrais do negócio, entidades e conceitos principais da plataforma, como usuário, professor, plano de aula, créditos, limites e assinatura.

Essa camada deve permanecer independente de frameworks externos sempre que possível.

## Application

A camada Application será responsável pelos casos de uso da plataforma. Ela coordenará operações como criação de planos de aula, geração com IA, controle de créditos, exportação e consulta de histórico.

Também deve concentrar contratos e interfaces para serviços externos, como provedores de IA e serviços de exportação.

## Infrastructure

A camada Infrastructure implementará integrações técnicas e dependências externas, incluindo:

- Acesso ao banco de dados com Entity Framework Core
- Persistência em PostgreSQL
- Serviços de e-mail
- Integrações com provedores de IA
- Implementações de armazenamento e exportação

## Web

A camada Web será a interface inicial da aplicação, construída com ASP.NET Core 8 usando MVC ou Blazor Server. A interface deve priorizar simplicidade, rapidez de uso e clareza para professores.

O Bootstrap 5 será utilizado para acelerar a construção visual do MVP.

## Banco PostgreSQL

O PostgreSQL será o banco de dados principal da plataforma. Ele armazenará usuários, planos de aula, histórico de geração, créditos, limites e dados comerciais.

## Identity

O ASP.NET Identity será utilizado para autenticação, autorização, gestão de usuários, recuperação de senha e controle inicial de perfis.

## Futuro Flutter Mobile

A arquitetura deve permitir a criação futura de um aplicativo mobile em Flutter. Para isso, os casos de uso e regras da aplicação devem ficar separados da interface web, facilitando a exposição de APIs quando necessário.

## Integração com múltiplos provedores de IA

A integração com IA deve ser baseada em abstrações para permitir troca ou combinação de provedores. O sistema deve evitar acoplamento direto com um único fornecedor, facilitando evolução técnica, controle de custos e resiliência.
