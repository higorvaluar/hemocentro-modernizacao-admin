# 🩸 Modernização dos Sistemas do Hemocentro de Palmas

**Resumo do Projeto:**  
O projeto consiste na **modernização completa do sistema web interno do Hemocentro de Palmas**, originalmente desenvolvido em **Python 1.x / Django 1.7** e integrado ao **Microsoft SQL Server**.  
A nova versão, denominada **Sistemas 2.0**, foi reconstruída sobre uma base atualizada de **Python 3.x e Django 4.x**, com layout modernizado, componentes visuais responsivos e foco em segurança, desempenho e manutenção simplificada.

---

## 🏥 Sobre o Projeto

O **Sistemas 2.0** é uma reestruturação profunda da aplicação legada do Hemocentro, com o objetivo de tornar a plataforma mais moderna, modular e segura.  
O trabalho é conduzido em ambiente controlado, garantindo a total integridade dos dados do banco original, que permanece ativo e inalterado durante todo o processo de refatoração.

Os módulos abarcados incluem:
- Administração e autenticação de usuários  
- Controle de áreas e permissões internas  
- Relatórios clínicos, laboratoriais e administrativos  
- Importação e exportação de dados entre unidades  
- Geração e visualização de laudos  
- Consultas e acompanhamento de doações e exames  

---

## 🎯 Objetivo da Modernização

- Atualizar a base de código para **Python 3.x e Django 4.x**, eliminando dependências obsoletas.  
- Reestruturar o front-end com **Jazzmin (AdminLTE 3)**, trazendo identidade visual moderna e responsiva.  
- Melhorar o desempenho geral e a legibilidade do código, reduzindo duplicações e trechos desnecessários.  
- Otimizar consultas e relatórios, mantendo **compatibilidade total com o banco MS SQL Server 2012**.  
- Separar variáveis sensíveis e segredos de ambiente, adotando boas práticas de segurança com `.env`.  
- Fornecer uma base escalável para futuras integrações e expansões.

---

## ⚙️ Stack Tecnológica

| Categoria           | Tecnologia                                 |
| ------------------- | ------------------------------------------ |
| Linguagem           | **Python 3.12**                            |
| Framework Web       | **Django 4.2 (LTS)**                       |
| Interface / Admin   | **Jazzmin (AdminLTE 3)**                   |
| Banco de Dados      | **MS SQL Server 2012**                     |
| Sistema Operacional | **Ubuntu Server 22.04 LTS (com XFCE)**     |
| Ambiente de Testes  | **Ambiente controlado de desenvolvimento** |
| Controle de Versão  | **Git (repositório privado)**              |

---

## 🚧 Desafios e Soluções

**Principais desafios do sistema legado:**
- Código extenso, acoplado e de difícil manutenção.  
- Lentidão em consultas complexas.  
- Layout ultrapassado e pouca responsividade.  
- Dependência de recursos descontinuados (Django 1.7 / Python 2).  

**Soluções implementadas:**
- Refatoração progressiva de *views* antigas com simplificação de lógica.  
- Criação de novas *views* para funcionalidades específicas, com base em boas práticas Django 4.  
- Migração e reorganização de *templates* (ex.: substituição de tags obsoletas como `{% ifequal %}`).  
- Implementação de variáveis de ambiente com `.env` para proteger segredos e credenciais.  
- Adoção de **Jazzmin/AdminLTE** para uma interface moderna, limpa e coerente com a identidade visual do Hemocentro.  
- Conexão estável e otimizada com o **banco MS SQL Server** via `mssql-django`.  

---

## 👨‍💻 Responsabilidades e Contribuições

- Planejamento e configuração do ambiente de testes em Ubuntu Server.  
- Integração completa entre Django 4.x e o banco MS SQL Server legado.  
- Refatoração de *views*, correção de relatórios e ajustes de compatibilidade.  
- Criação de novos *templates* e padronização visual com Jazzmin.  
- Implementação de variáveis de ambiente e boas práticas de segurança.  
- Testes e validações diretas no ambiente de homologação interno.

---

## 📈 Status Atual e Próximos Passos

**Status Atual:**  
- ✅ Login unificado funcional com autenticação Django.  
- ✅ Relatórios principais e módulos administrativos em operação.  
- ⚙️ Ajustes em *templates* e refatoração de *views* complexas em andamento.  
- 🧩 Ambiente de testes totalmente funcional e isolado do banco de produção.  

**Próximos Passos:**  
- Ativar **multi-banco de dados** para replicação entre unidades.  
- Testar e habilitar **envio automático de laudos por e-mail** (já implementado no template e view).  
- Revisar **importação/exportação de dados**, com foco na segurança entre conexões.  
- Realizar auditoria final e revisão de permissões por área.  
- Documentar fluxos internos e definir padrão de *deploy* para produção.  

---

## 🔒 Nota sobre Confidencialidade

Este projeto é **interno e confidencial**, de uso exclusivo do **Hemocentro de Palmas**.  
Nenhum dado sensível, credencial, endereço de servidor ou estrutura de rede deve ser publicado em repositórios públicos.  
Todo o código-fonte é mantido em **repositório privado Git**, e o acesso é restrito à equipe técnica autorizada.

---
📘 **Autor:** Higor Valuar  
🧩 **Projeto:** Modernização dos Sistemas Internos do Hemocentro
📅 **Fase Atual:** Refatoração e validação prática dos módulos principais
