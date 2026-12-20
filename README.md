Desafio de Cibersegurança — Estudo de Caso em Ambiente Controlado

Aviso: Este repositório tem finalidade exclusivamente educacional, desenvolvido como parte de um desafio prático em ambiente controlado e isolado (arquivos e diretório de teste).

📋 Objetivo

Documentar os experimentos realizados durante as aulas, compreendendo o funcionamento básico de mecanismos de criptografia de arquivos e registro de eventos, bem como as principais estratégias de detecção e prevenção contra esse tipo de ameaça.

📁 Estrutura do Repositório
text
.
├── images/                  # Capturas de tela dos testes realizados (opcional)
├── test_files/              # Arquivos fictícios utilizados apenas para validação
├── README.md                # Documentação do projeto
└── ...                      # Demais arquivos e scripts do laboratório
🛠️ Tecnologias e Conceitos Utilizados
Linguagem: Python 3
Bibliotecas: cryptography (criptografia simétrica com Fernet), os (manipulação de caminhos e arquivos)
Conceitos:
Geração e gerenciamento de chaves simétricas
Fluxo de criptografia e descriptografia em diretório isolado
Boas práticas de segurança e mitigação de riscos
🧪 Como os Testes Foram Conduzidos
Criação de um diretório isolado (test_files/) contendo apenas arquivos fictícios para validação.
Execução controlada dos testes de criptografia e descriptografia apenas sobre os arquivos de teste.
Validação da integridade dos arquivos após a restauração com a chave gerada.
Registro dos resultados por meio de capturas de tela armazenadas na pasta /images.
🛡️ Reflexão e Medidas Defensivas

Durante o estudo, ficam evidentes alguns pontos críticos para a proteção de sistemas reais:

Backups regulares e isolados (regra 3-2-1): principal defesa contra perda de disponibilidade por criptografia indevida.
Princípio do menor privilégio: limitar permissões de escrita e execução reduz o impacto de processos não autorizados.
Monitoramento e EDR/Antivírus: detecção de alterações em massa no sistema de arquivos e conexões de saída suspeitas.
Conscientização e engenharia social: evitar a execução de arquivos desconhecidos e manter sistemas e dependências atualizados.

📸 Evidências 
Na pasta ./imagens

images/teste-criptografia.png — Exemplo da execução em diretório de teste
images/teste-descriptografia.png — Restauração dos arquivos de teste
📚 Referências
Documentação oficial da biblioteca cryptography
Boas práticas de resposta a incidentes e prevenção contra ransomware (NIST / OWASP)
