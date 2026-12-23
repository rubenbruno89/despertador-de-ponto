# ⏰ Despertador de Ponto

Aplicação web que lembra você de registrar o ponto na hora certa, com alerta sonoro no navegador e notificações no celular via [ntfy.sh](https://ntfy.sh).

🔗 **Acesse:** https://rubenbruno89.github.io/despertador-de-ponto/

## ✨ Funcionalidades

- Quatro marcações: entrada, saída para intervalo, retorno e saída final
- Cálculo automático da saída pela carga horária, com edição manual
- Notificações agendadas no ntfy.sh, com antecedência e mensagem por etapa
- Ativação individual de cada alerta
- Relógio em tempo real, próximo registro e contagem regressiva
- Indicador da etapa atual da jornada
- Várias jornadas, com escolha dos dias de trabalho
- Configurações salvas no navegador (LocalStorage)
- Layout responsivo, com tema claro e escuro

## 🚀 Como usar

1. Instale o aplicativo **ntfy** no celular ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy) ou [iOS](https://apps.apple.com/us/app/ntfy/id1625396347)).
2. Abra o [site](https://rubenbruno89.github.io/despertador-de-ponto/) e veja o tópico em **Configurações**.
3. No aplicativo ntfy, assine esse mesmo tópico.
4. Ajuste seus horários.
5. Clique em **Testar notificação**.
6. Clique em **Ativar avisos no celular**.

## ⚠️ Limitações

- Os avisos são agendados para as próximas 72 horas. Abra a página pelo menos a cada 2 dias, e depois do fim de semana, para renovar o agendamento.
- O som só toca com a página aberta, após pelo menos um clique nela.
- Feriados e férias não são reconhecidos: desative os avisos nesses períodos.
- O ntfy.sh gratuito tem limite diário de mensagens.

## 🔒 Privacidade

As configurações ficam somente no seu navegador. O tópico e o texto das notificações são enviados ao ntfy.sh. Como qualquer pessoa que saiba o nome do tópico pode ler e enviar mensagens, use um nome difícil de adivinhar e não inclua dados pessoais.

## 🛠️ Tecnologias

HTML5, CSS3 e JavaScript puro, sem frameworks nem servidor próprio (apenas fontes do Google Fonts).

## 💻 Executar localmente

```bash
git clone https://github.com/rubenbruno89/despertador-de-ponto.git
```

Depois, abra o arquivo `index.html` no navegador.

## 👤 Autor

[@rubenbruno89](https://github.com/rubenbruno89)
