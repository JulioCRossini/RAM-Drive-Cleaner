# ClearDrive (RAM Drive Cleaner) 🚀

Bem-vindo ao repositório de apresentação do **ClearDrive**!

> ⚠️ **Nota Importante:** Este repositório público contém apenas a documentação, arquitetura e o caso de sucesso da aplicação. O código-fonte original, arquivos de configuração e regras de negócio são **privados** e permanecem sob a infraestrutura interna da empresa **Sistema RAM**, visando garantir a segurança das credenciais (OAuth2) e a total privacidade dos dados e contas dos clientes gerenciados.

---

## 📝 Sobre o Projeto
O **ClearDrive** é uma solução inteligente de automação desenvolvida internamente na **Sistema RAM**. O objetivo principal do projeto é otimizar, centralizar e simplificar o monitoramento de armazenamento e a limpeza de backups antigos das contas do Google Drive dos clientes da empresa.

## 💡 O Problema (A "Comida de Tempo")
Anteriormente, a equipe técnica enfrentava um grande gargalo operacional diariamente. Era necessário realizar processos manuais de login em dezenas de contas diferentes para verificar o status do espaço em disco e efetuar a limpeza de arquivos antigos. Esse processo repetitivo gerava uma enorme perda de tempo técnico, que poderia ser focado em tarefas mais estratégicas de suporte e infraestrutura.

## 🛠️ A Solução desenvolvida
Desenvolvido por **Júlio César Rossini**, o sistema foi construído do zero utilizando **Inteligência Artificial** para acelerar o desenho da arquitetura, refatoração de código e garantir as melhores práticas de integração com as APIs oficiais do Google.

A aplicação conta com:
* **Autenticação Centralizada (OAuth2):** Integração segura via Google Cloud Console com acesso offline configurado em modo de produção (utilizando *Refresh Tokens* persistentes), eliminando a necessidade de logins manuais constantes ou expiração a cada 7 dias.
* **Monitoramento Automatizado:** Varredura inteligente do espaço utilizado em cada conta de backup.
* **Rotina Inteligente de Limpeza:** Identificação e exclusão automatizada de arquivos/backups antigos com base em regras de retenção predefinidas.

## 🚀 Impacto Operacional e Resultados
Com a implementação do ClearDrive, o processo de manutenção que antes demandava horas de cliques e trocas de contas manuais passou a rodar de forma 100% automatizada no servidor interno. 
* **Eliminação total do gargalo de tempo** diário da equipe técnica.
* **Maior confiabilidade** na retenção de backups dos clientes.
* **Segurança da informação** reforçada por meio do controle centralizado de tokens de acesso.

---
*Estudo de caso e projeto de automação desenvolvidos por Júlio César Rossini sob a infraestrutura da Sistema RAM.*
