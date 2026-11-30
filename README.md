<div align="center">

<img src="favicon.svg" width="72" alt="Muller Mendes">

# Muller Mendes

**Finanças pessoais num só lugar: contas, cartões, investimentos, ações e metas.**

Sem servidor e sem cadastro. Os dados ficam no seu aparelho.

![versão](https://img.shields.io/badge/versão-3.6.608-22d3ee?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-iPad%20%C2%B7%20iPhone%20%C2%B7%20web-34d399?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-Electron-60a5fa?style=flat-square)
![JavaScript puro](https://img.shields.io/badge/JavaScript-puro-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![offline](https://img.shields.io/badge/funciona-offline-a78bfa?style=flat-square)

[**Abrir o app**](https://mmendeswse.github.io/minhas-financas/) ·
[Instalar no iPad](INSTALAR-NO-IPAD.md) ·
[Instalar no computador](INSTALAR-NO-COMPUTADOR.md)

<img src="assets/images/readme/dashboard.jpg" alt="Dashboard do Muller Mendes" width="900">

<sub>Capturas feitas com os dados de demonstração.</sub>

</div>

---

## Sumário

- [Destaques](#destaques)
- [Telas](#telas)
- [Funcionalidades](#funcionalidades)
- [Como usar](#como-usar)
- [Seus dados e privacidade](#seus-dados-e-privacidade)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Desenvolvimento](#desenvolvimento)

## Destaques

| | |
|---|---|
| 📊 **Dashboard completo** | Patrimônio, saldo bancário, bolsa, receitas e despesas do mês, com gráficos interativos |
| 🧾 **Importa o extrato do Nubank** | Lê o PDF do extrato de custódia: caixinhas, CDB, Tesouro e ações, mantendo só o que está no extrato |
| 📈 **Bolsa ao vivo** | Ibovespa, S&P 500, NASDAQ, dólar, ouro, criptos, gráficos de velas e notícias do mercado |
| ☁️ **Backup no Google Drive** | Salva e importa o backup numa pasta escolhida por você, a mesma no iPad e na web |
| 🔄 **Sincronização entre aparelhos** | Dados criptografados (AES-GCM 256), com código da conta e QR code |
| 🔒 **Senha e Face ID / Touch ID** | Bloqueio com senha numérica e biometria, como os outros apps do iPad |
| 📅 **Google Agenda** | Contas a pagar, receitas e metas numa agenda própria, com alertas |
| 📴 **Funciona offline** | PWA instalável: abre sem internet e mostra a última cotação guardada |

## Telas

<table>
  <tr>
    <td width="50%"><img src="assets/images/readme/investimentos.jpg" alt="Investimentos"><br><b>Investimentos</b>: aplicado, resultado, bruto, imposto (IR + IOF) e líquido, com o logo do banco</td>
    <td width="50%"><img src="assets/images/readme/acoes.jpg" alt="Ações"><br><b>Ações</b>: carteira com cotação automática, variação, rentabilidade e resultado</td>
  </tr>
  <tr>
    <td colspan="2"><img src="assets/images/readme/relatorios.jpg" alt="Relatórios"><br><b>Relatórios</b>: receitas × despesas com média e saldo, e evolução do patrimônio</td>
  </tr>
</table>

## Funcionalidades

<details open>
<summary><b>Dia a dia</b></summary>

- **Bancos**: saldo sempre calculado a partir das entradas e despesas, nunca digitado
- **Entradas e despesas** por categoria, banco e cartão, com busca, filtros e ordenação
- **Cartões de crédito**: limite usado e disponível calculado pela fatura
- **Contas a pagar** com status automático (pendente, pago ou atrasado) e **alertas** no sino
- **Metas** com barra de progresso, prazo e valor que falta

</details>

<details open>
<summary><b>Investimentos e bolsa</b></summary>

- **Renda fixa, Tesouro, fundos, caixinhas e cripto**: aplicado, resultado, IR regressivo, IOF, líquido, dias até o vencimento e rentabilidade anualizada
- **Importação do extrato do Nubank (PDF)**: atualiza os valores e remove o que não está mais no extrato. Nas caixinhas, o extrato não traz o valor aplicado, então o rendimento é estimado pelo IR
- **Ações, FIIs, ETFs e BDRs** com cotação automática (brapi.dev, Yahoo e Stooq) e logo de cada empresa
- **Guia Bolsa**: índices, dólar, ouro, criptomoedas, gráfico de velas ou linha e notícias do dia
- **Relatórios** por período (3, 6 ou 12 meses), com médias e evolução patrimonial

</details>

<details open>
<summary><b>Dados, segurança e integrações</b></summary>

- **Backup** em arquivo `.json` ou direto no **Google Drive**, sempre substituindo o arquivo anterior
- **Sincronização** entre aparelhos por um Gist privado do GitHub, com os dados criptografados
- **Senha numérica** e **Face ID / Touch ID** (WebAuthn) para abrir o app
- **Google Agenda**: eventos de contas, receitas e metas
- **Perfil** com avatar (foto, personagem ou emoji)

</details>

## Como usar

| Onde | Como |
|---|---|
| 🌐 **Navegador** | Abra **https://mmendeswse.github.io/minhas-financas/** |
| 📱 **iPad / iPhone** | No Safari: Compartilhar → *Adicionar à Tela de Início* ([passo a passo](INSTALAR-NO-IPAD.md)) |
| 💻 **Windows** | Programa em Electron na pasta `desktop/` ([passo a passo](INSTALAR-NO-COMPUTADOR.md)) |
| 📂 **Local** | Abra o `index.html` no navegador; não precisa instalar nada |

Na primeira vez, o app abre com **dados de demonstração**. Para começar com os
seus dados, use **Apagar exemplo e começar do zero** no aviso do Dashboard ou
**Configurações → Dados de demonstração**.

## Seus dados e privacidade

- Tudo fica no armazenamento do próprio navegador (`localStorage`). O app não
  tem servidor.
- A internet só é usada para buscar cotações e notícias e, se você ativar, para
  o Google Drive, o Google Agenda e a sincronização.
- Limpar os dados do navegador apaga os seus dados. **Faça backup**
  (Configurações → Exportar ou Google Drive).
- **Sincronização:** os dados vão criptografados para um Gist privado do seu
  GitHub. O código da conta funciona como senha: quem tem o código vê e altera
  os dados. Se perder um aparelho, use **Trocar código**.
- **A senha do app impede o acesso casual, mas não criptografa os dados
  guardados no aparelho.** O app nunca pede senha de banco ou de cartão.

## Estrutura do projeto

```
financas/
├── index.html              # estrutura da página
├── sw.js                   # service worker (cache e uso offline)
├── manifest.webmanifest    # instalação como app (PWA)
├── css/style.css           # tema escuro, estilo terminal financeiro
├── js/
│   ├── app.js              # interface: navegação, telas, modais e eventos
│   ├── armazenamento.js    # salvar, carregar, exportar e importar dados
│   ├── financeiro.js       # bancos, entradas, despesas e cartões
│   ├── investimentos.js    # investimentos, ações, IR/IOF e patrimônio
│   ├── graficos.js         # gráficos (Chart.js) e seus plugins
│   ├── cotacoes.js         # cotações, indicadores e notícias
│   ├── extrato.js          # leitura do extrato do Nubank em PDF
│   ├── relatorio.js        # leitura do relatório de mercado em PDF
│   ├── drive.js            # backup no Google Drive
│   ├── agenda.js           # Google Agenda
│   ├── sincronizacao.js    # sincronização criptografada (Gist, código e QR)
│   ├── bloqueio.js         # senha e Face ID / Touch ID
│   ├── avatar.js           # perfil e avatar
│   ├── emojis.js           # emojis das categorias
│   └── vendor/             # Chart.js, PDF.js, QR code (incluídos para uso offline)
├── assets/                 # ícones, logos dos bancos e imagens
└── desktop/                # programa para Windows (Electron)
```

`app.js` é o único arquivo que mexe no HTML. Os demais só fazem cálculos ou
acessam dados.

## Desenvolvimento

Não há etapa de build. Basta servir a pasta:

```bash
python3 -m http.server 8765
```

e abrir `http://localhost:8765`. A cada versão nova, o número em `js/app.js`,
`index.html` e `sw.js` e o nome do cache em `sw.js` mudam juntos, para o iPad
baixar os arquivos novos.
