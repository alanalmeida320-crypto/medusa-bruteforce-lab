# medusa-bruteforce-lab

# Laboratório de Ataques de Força Bruta com Medusa e Kali Linux

Este repositório documenta um laboratório de segurança ofensiva usando **Kali Linux**, a ferramenta **Medusa** e ambientes vulneráveis (**Metasploitable 2** e **DVWA**), com foco em ataques de **força bruta** e **password spraying** em serviços como FTP, aplicações Web e SMB.

> ⚠️ **Aviso Legal**  
> Todo o conteúdo aqui é destinado **exclusivamente a estudos em ambiente controlado e autorizado**.  
> Nunca execute essas técnicas em sistemas para os quais você **não tem permissão explícita**.

---

## 🎯 Objetivos do Projeto

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB).
- Utilizar o **Kali Linux** e o **Medusa** para auditoria de segurança em um ambiente de laboratório.
- Documentar o processo técnico de forma clara e reprodutível.
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.
- Utilizar o **GitHub** como portfólio técnico para registrar evidências e aprendizados.

---

## 🧱 Arquitetura do Laboratório

Ambiente montado em **VirtualBox**, utilizando rede **host-only** / **rede interna**.

- **VM 1 – Atacante**
  - Sistema: Kali Linux
  - Função: executar Nmap, Medusa e testes contra serviços vulneráveis.

- **VM 2 – Alvo 1**
  - Sistema: Metasploitable 2
  - Serviços usados: FTP, SSH, SMB, HTTP, etc.

- **VM 3 – Alvo 2 (opcional)**
  - Sistema: Linux com **DVWA** (Damn Vulnerable Web Application) instalado  
    *(pode ser na própria Metasploitable 2 ou em outra VM)*.

Exemplo de topologia utilizada:

```text
[Host] 
   │
   └── [VirtualBox Host-Only Network: 192.168.56.0/24]
        ├── Kali Linux        -> 192.168.56.10
        ├── Metasploitable 2  -> 192.168.56.20
        └── DVWA (opcional)   -> 192.168.56.30
