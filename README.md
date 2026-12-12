# Simulação de Ataque de Brute Force com Medusa e Kali Linux (Protocolo SMB)

> **Desafio de Projeto — Bootcamp Santander Cibersegurança (DIO)**  
> Documentação técnica de laboratório prático de *Ethical Hacking* focado na exploração de credenciais fracas no serviço SMB, enumeração de usuários, criação de *wordlists*, execução de ataques automatizados com Medusa, validação de acesso via `smbclient` e análise de mitigação.

---

## 📋 Índice
1. [Objetivo e Escopo](#-objetivo-e-escopo)
2. [Infraestrutura do Laboratório](#-infraestrutura-do-laboratório)
3. [Fundamentos e Ferramentas Estudadas](#-fundamentos-e-ferramentas-estudadas)
4. [Passo a Passo da Execução (Lab SMB)](#-passo-a-passo-da-execução-lab-smb)
   - [4.1 Reconhecimento e Enumeração SMB](#41-reconhecimento-e-enumeração-smb)
   - [4.2 Criação de Wordlists de Usuários e Senhas](#42-criação-de-wordlists-de-usuários-e-senhas)
   - [4.3 Ataque com Medusa (Brute Force e Password Spraying)](#43-ataque-com-medusa-brute-force-e-password-spraying)
   - [4.4 Validação de Acesso com smbclient](#44-validação-de-acesso-com-smbclient)
5. [Cenários Complementares Abordados](#-cenários-complementares-abordados)
6. [Análise Crítica: Ferramentas Clássicas, IA, Web e Falsos-Positivos](#-análise-crítica-ferramentas-clássicas-ia-web-e-falsos-positivos)
7. [Medidas de Mitigação e Defesa](#-medidas-de-mitigação-e-defesa)

---

## 🎯 Objetivo e Escopo

Demonstrar, em ambiente controlado e isolado, como ambientes corporativos mal configurados e políticas de senhas fracas permitem o comprometimento de serviços de rede como o **SMB (Server Message Block)**. O fluxo cobre desde a identificação do alvo e enumeração de contas até a exploração via tentativa e erro paralela e a comprovação pós-exploração.

**Aviso Legal:** Todos os testes descritos foram realizados exclusivamente em máquinas virtuais locais isoladas para fins educacionais e de segurança defensiva.

---

## 🖥️ Infraestrutura do Laboratório

* **Máquina Atacante:** Kali Linux (VirtualBox/VMware em rede isolada *Host-Only* / Rede Interna)
* **Máquina Alvo:** Metasploitable 2 (Linux propositalmente vulnerável)
* **Alvo de Rede (Exemplo de Lab):** `192.168.56.101` (Porta TCP 139 / 445 - Samba/SMB)
* **Ferramentas Utilizadas:** `nmap`, `enum4linux`, `medusa`, `smbclient`, `crunch`

---

## 🛠️ Fundamentos e Ferramentas Estudadas

Durante o módulo, foram comparadas as principais técnicas de ataques baseados em credenciais e as ferramentas nativas do Kali Linux:

| Técnica / Ferramenta | Descrição e Aplicação |
| :--- | :--- |
| **Brute Force** | Tentativa sistemática de múltiplas combinações de usuários e senhas contra um serviço até encontrar uma credencial válida. |
| **Password Spraying** | Testar poucas senhas comuns/padrão contra uma lista ampla de usuários enumerados, evitando o bloqueio de contas (*account lockout*). |
| **Credential Stuffing** | Uso automatizado de pares de login e senha obtidos em vazamentos anteriores, explorando a reutilização de senhas. |
| **Medusa** | Ferramenta modular, rápida e paralela para ataques de força bruta em rede via linha de comando (foco principal do desafio). |
| **Hydra / Ncrack / Patator** | Ferramentas alternativas para força bruta multi-protocolo (SSH, FTP, SMB, RDP, HTTP). |
| **John the Ripper** | Ferramenta dedicada à quebra offline de *hashes* de senhas. |
| **WPScan** | Scanner de vulnerabilidades e força bruta especializado em ambientes WordPress. |

---

## 🚀 Passo a Passo da Execução (Lab SMB)

### 4.1 Reconhecimento e Enumeração SMB
Verificação de alcance do host alvo, identificação do serviço Samba ativo nas portas `139` e `445` e enumeração de usuários válidos no sistema:

```bash
# 1. Verificar conectividade com o alvo
ping -c 4 192.168.56.101

# 2. Mapear portas e versões do serviço SMB
nmap -sV -p 139,445 192.168.56.101

# 3. Enumerar usuários e compartilhamentos via SMB (Null Session)
enum4linux -U 192.168.56.101
