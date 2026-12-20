# 🛡️ Laboratório de Defesa Cibernética: Análise de Entropia e Mitigação de Ameaças em Python

Projeto prático desenvolvido para o desafio de Cibersegurança da **DIO**, com foco em **Blue Team**, detecção quantitativa de anomalias e documentação de controles defensivos contra ameaças como *ransomware* e *keyloggers* em ambiente educacional controlado.

---

## 🎯 Objetivos do Projeto

- Compreender, sob a ótica defensiva, os padrões comportamentais associados à criptografia em massa (*ransomware*) e à captura não autorizada de eventos (*keyloggers*).
- Aplicar conceitos de **Ciência de Dados** (Entropia de Shannon e análise estatística de eventos de I/O) para identificar arquivos e comportamentos anômalos em dados sintéticos de laboratório.
- Documentar uma arquitetura prática de **Defesa em Profundidade** voltada a ambientes corporativos e estações Windows.

---

## 🧱 Arquitetura e Estrutura do Repositório

![Arquitetura Defensiva do Laboratório](images/01-arquitetura-defensiva.png)

```text
├── dados_sinteticos/   # Datasets fictícios de telemetria e amostras benignas de teste
├── src/                # Scripts modulares em Python para análise defensiva
│   ├── analisador_entropia.py   # Cálculo de Entropia de Shannon por arquivo
│   ├── monitor_telemetria_io.py # Detecção de picos de modificação em logs sintéticos
│   └── auditor_postura_local.py # Checklist automatizado de hardening básico
├── images/             # Evidências visuais, gráficos e capturas do laboratório
├── requirements.txt    # Dependências Python do projeto
└── .env.exemplo        # Modelo de variáveis de ambiente (sem credenciais reais)
```

---

## 🔬 Fundamentação Analítica (Blue Team + Ciência de Dados)

### 1. Detecção de Criptografia em Massa via Entropia de Shannon
Arquivos de texto comum (`.txt`, `.csv`, `.json`) possuem alta previsibilidade estatística e tendem a apresentar entropia entre **3,5 e 5,5 bits/byte**. Já arquivos submetidos a algoritmos de criptografia forte ou alta compressão aproximam-se da uniformidade estatística, alcançando valores entre **7,5 e 8,0 bits/byte**.

$$H(X) = -\sum_{i=1}^{n} P(x_i)\log_2 P(x_i)$$

Ao combinar a variação abrupta de entropia ($\Delta H$) com a taxa de renomeação/modificação de arquivos por segundo em logs sintéticos, o módulo analítico classifica eventos normais versus comportamento anômalo.

![Distribuição de Entropia de Shannon](images/02-distribuicao-entropia-shannon.png)

### 2. Auditoria de Indicadores de Comprometimento (IoCs)
No contexto defensivo contra captura indevida de entrada (*keylogging*), a detecção concentra-se em telemetria de comportamento:
- Monitoramento de processos sem assinatura digital iniciados a partir de diretórios temporários (`%APPDATA%`, `%TEMP%`).
- Auditoria de conexões de saída incomuns (ex.: portas SMTP 25, 465 ou 587 originadas por processos de usuário não autorizados).
- Verificação de persistência indevida em chaves de inicialização do sistema e tarefas agendadas.

![Relatório de Alerta de Anomalia no Terminal](images/03-alerta-anomalia-terminal.png)

---

## ⚙️ Como Executar o Ambiente (Windows / PowerShell)

1. **Clone o repositório:**
   ```powershell
   git clone [https://github.com/artuart-little/lab-defesa-cibernetica-entropia-python.git](https://github.com/artuart-little/lab-defesa-cibernetica-entropia-python.git)
   cd lab-defesa-cibernetica-entropia-python
   ```

2. **Crie e ative o ambiente virtual:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. **Instale as dependências:**
   ```powershell
   pip install -r requirements.txt
   ```

4. **Execute o analisador sobre os dados sintéticos:**
   ```powershell
   python src/analisador_entropia.py
   ```

---

## 🛡️ Reflexão sobre Defesa, Prevenção e Mitigação

A proteção efetiva contra ameaças modernas não depende de uma única barreira, mas de camadas complementares (**Defesa em Profundidade**):

![Matriz de Mitigação e Defesa em Profundidade](images/04-matriz-mitigacao-defesa.png)

| Camada de Defesa | Mecanismo Prático | Impacto na Mitigação |
| :--- | :--- | :--- |
| **EDR / Antivírus Comportamental** | Monitoramento de chamadas de API, acesso em massa a arquivos e heurística de entropia | Bloqueia ações anômalas em tempo real, mesmo para ameaças sem assinatura prévia (*zero-day*) |
| **Firewall e Segmentação de Rede** | Filtragem de tráfego de saída (*egress filtering*) e bloqueio de portas SMTP não autorizadas | Impede exfiltração de logs e comunicação com servidores de comando e controle (C2) |
| **Sandboxing e Isolamento** | Execução de arquivos desconhecidos e laboratórios em VMs ou contêineres isolados | Contém o raio de impacto (*blast radius*) e protege o sistema hospedeiro |
| **Princípio do Menor Privilégio** | Contas de uso diário sem permissão de administrador e controle rigoroso de ACLs em pastas | Impede alteração de serviços críticos, exclusão de *Shadow Copies* e persistência em nível de sistema |
| **Estratégia de Backup 3-2-1-1** | 3 cópias dos dados, em 2 mídias distintas, 1 externa (*off-site*) e 1 imutável/offline | Elimina a alavancagem de extorsão por *ransomware* e garante continuidade operacional |
| **Conscientização do Usuário** | Treinamentos contínuos contra *phishing*, validação de anexos/macros e uso de MFA | Reduz o principal vetor inicial de comprometimento em ambientes corporativos |

---

## ⚠️ Aviso Ético e de Escopo

Todo o conteúdo deste repositório tem finalidade **estritamente educacional e defensiva**, construído sobre dados sintéticos e análise de indicadores de segurança. Nenhum código malicioso, artefato ofensivo ou credencial sensível é distribuído neste projeto.

---

## 👨‍💻 Autor

**Artur Almeida**  
Estudante de Ciência de Dados e Inteligência Artificial — UFPB  
GitHub: [@artuart-little](https://github.com/artuart-little)
