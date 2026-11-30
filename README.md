# MVP Digital Insomnia — Front-end

Esta página permite preencher informações sobre rotina, uso de telas, cafeína e ambiente de descanso. Ao enviar o formulário, o JavaScript transforma os valores preenchidos em um JSON e solicita à API uma classificação estimada.

O projeto é uma demonstração acadêmica baseada em dados simulados. As categorias exibidas não são diagnóstico nem orientação médica.

## Como funciona o formulário

1. Abra `index.html` em um navegador.
2. Inicie a API do projeto `mvp-digital-insomnia-api` em `http://127.0.0.1:5000`.
3. Preencha todos os campos obrigatórios e selecione **Estimar categoria**.
4. O front-end envia uma requisição `POST` para `http://127.0.0.1:5000/digital-insomnia/predict`.
5. A resposta da API é apresentada como categoria estimada. Se a API não estiver disponível ou retornar um erro, o formulário mostra uma mensagem de falha.

O formulário converte os campos numéricos para números, transforma os horários de `HH:MM` em hora decimal (por exemplo, `23:30` vira `23.5`) e converte o filtro de luz azul em `true` ou `false`. Os seletores exibem rótulos em português, mas enviam os valores esperados pelo modelo.

## O que cada campo representa

### Perfil e rotina

| Campo | O que informar | Como o valor é usado |
| --- | --- | --- |
| Idade | Idade em anos, de 16 a 65 | Número inteiro (`age`). |
| Gênero | Masculino, Feminino ou Não binário | Enviado como `Male`, `Female` ou `Non-Binary` (`gender`). |
| Cronotipo | Matutino, Noturno ou Intermediário | Corresponde a `Early Bird`, `Night Owl` ou `Intermediate` (`chronotype`). |
| Ocupação | Estudante, Trabalhador, Aposentado, Freelancer ou Desempregado | Corresponde a `Student`, `Professional`, `Retired`, `Freelancer` ou `Unemployed` (`occupation`). |
| Horário habitual de dormir | Horário no formato de 24 horas | Convertido para hora decimal (`bedtime_hour`). |
| Atividade física diária | Minutos de atividade física por dia | Número inteiro de minutos (`physical_activity_min`). |

### Uso de telas e cafeína

| Campo | O que informar | Como o valor é usado |
| --- | --- | --- |
| Tempo de tela antes de dormir | Minutos de uso antes de dormir, de 5 a 240 | Número inteiro (`screen_time_before_bed_min`). |
| Categoria de aplicativo mais usada | Vídeos curtos, Jogos, Redes sociais, Mensagens, Streaming de vídeo, Notícias ou Leitura online | Enviada como `Short-Form Video`, `Gaming`, `Social Media`, `Messaging`, `Streaming`, `News` ou `E-Reading` (`primary_app_category`). |
| Brilho da tela | Porcentagem, de 5% a 100% | Número inteiro (`screen_brightness_pct`). |
| Filtro de luz azul | Ativado ou Desativado | Enviado como valor booleano `true` ou `false` (`blue_light_filter_on`). |
| Cafeína consumida no dia | Quantidade total em miligramas | Número inteiro em mg (`caffeine_intake_mg`). |
| Horário da última cafeína | Horário da última ingestão, no formato de 24 horas | Convertido para hora decimal (`caffeine_last_hour`). |

### Ambiente de descanso

| Campo | O que informar | Como o valor é usado |
| --- | --- | --- |
| Temperatura do quarto | Temperatura em graus Fahrenheit (°F) | Número decimal (`room_temperature_f`). |
| Ruído ambiente | Nível de ruído em decibéis (dB) | Número decimal (`ambient_noise_db`). |

## Categorias previstas

- **No Debt:** sem déficit de sono segundo a classe do dataset.
- **Mild:** déficit leve.
- **Moderate/Severe:** categorias moderada e grave agrupadas durante o treinamento do modelo.

Esses nomes descrevem as classes usadas pelo modelo; a previsão não avalia clinicamente a qualidade do sono.

## Arquivos

- `index.html`: estrutura do formulário e conteúdo da página.
- `style.css`: estilos e layout responsivo.
- `scripts.js`: opções dos seletores, validação do formulário, conversões, envio à API e apresentação do resultado.