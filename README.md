> A privacidade financeira é um direito. Este guia reúne recursos para quem busca **soberania, dinheiro incensurável e o menor rastro de vigilância possível**.

<h1 align="center" id="Índice">§ | Índice</h1>

1. [Introdução](#introducao)
2. [Carteiras](#carteiras)
3. [Comprando criptomoedas](#comprando)

<h1 align="center" id="introducao">01 | Introdução</h1>

## O que é KYC?

> [!IMPORTANT]
> KYC significa *Know Your Customer* (Conheça seu cliente), um processo projetado para proteger instituições financeiras contra fraude, corrupção, lavagem de dinheiro e financiamento ao terrorismo.
>
> A realidade é que o KYC é um **ataque direto à nossa privacidade** e coloca a sociedade em desvantagem contra os governos. **Os criminosos de fato não se importam com políticas de KYC**. Eles sabem perfeitamente como evitá-las, usando empresas de fachada, laranjas e bancos cúmplices. Na verdade, a maioria deles usa o sistema fiduciário e nem mesmo precisa de criptomoedas.

— [KYCnot.me ↗](https://kycnot.me/about#what-is-kyc) [Traduzido do inglês]

## Por que apenas Bitcoin e Monero?

> [!IMPORTANT]
> **Bitcoin:** É a centelha inicial da moeda descentralizada. Um projeto sólido com uma comunidade forte. É a criptomoeda mais conhecida e difundida.
>
> **Monero:** Se você busca dinheiro digital verdadeiramente privado, o Monero é a escolha. Foi projetado para a privacidade, funciona como dinheiro físico em espécie (fungível), conta com taxas baixas e é apoiado por uma comunidade dedicada e de longa data.

— [KYCnot.me ↗](https://kycnot.me/about#why-only-bitcoin-and-monero) [Traduzido do inglês]

<h1 align="center" id="carteiras">02 | Carteiras</h1>

## Custódia: Custodial vs. Não-Custodial

- **Custodial (Centralizado):** Uma empresa (como uma corretora ou serviço web) guarda as chaves privadas por você. É como deixar dinheiro no banco: oferece a conveniência de recuperar a conta caso esqueça a senha, mas você não possui soberania. Se a instituição quebrar, sofrer intervenção judicial ou congelar sua conta, você perde o acesso imediato ao seu capital.

> [!IMPORTANT]
> **"Not your keys, not your coins"** *(Se não são suas chaves, não são suas moedas).*

- **Não-Custodial (Soberano):** Apenas você detém as chaves privadas. Nenhuma empresa, governo ou terceiro pode congelar, confiscar ou impedir suas transações. A soberania é total, mas a responsabilidade pelo backup também é: se você perder suas palavras de recuperação (*seed phrase*), não existe suporte técnico para reaver o saldo.

> [!CAUTION]
> **Regras de ouro para sua chave de recuperação (Seed Phrase):**
> - NUNCA tire fotos, capturas de tela ou cópias digitais.
> - NUNCA salve em computadores, celulares, blocos de notas ou serviços em nuvem.
> - NUNCA envie ou digite suas 12/24 palavras para ninguém (equipes de suporte legítimas jamais pedirão suas palavras).
> - Guarde anotado à mão em papel resistente ou, preferencialmente, gravado em uma placa de aço.

---

## Conectividade: Hot Wallet vs. Cold Wallet

- **Hot Wallet (Carteira Quente):** Aplicativos instalados em computadores ou celulares conectados à internet. Proporcionam muita agilidade para transacionar no dia a dia, mas possuem maior superfície de ataque por estarem expostos a vírus, malwares e invasões no sistema operacional.

> [!TIP]
> **Uso recomendado:** Pequenas quantias, despesas cotidianas e pagamentos instantâneos (como na Lightning Network).

- **Cold Wallet (Carteira Fria):** Dispositivos ou métodos que mantêm as chaves privadas 100% isoladas da internet (como Hardware Wallets dedicadas ou computadores *air-gapped*). As transações são assinadas em ambiente offline antes de serem enviadas para a rede.

> [!TIP]
> **Uso recomendado:** Armazenamento seguro de longo prazo da sua reserva de valor e economias principais.

---

### On-Chain · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#1-on-chain)
> [!NOTE]
> Transações registradas diretamente na blockchain do Bitcoin e protegidas pelo consenso de Proof of Work. Os blocos são produzidos, em média, a cada 10 minutos, mas o tempo de confirmação e as taxas variam conforme as condições da rede.

- [BlueWallet](https://bluewallet.io/)

### Lightning · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#2-lightning-network)
> [!NOTE]
> Rede de pagamentos construída sobre Bitcoin, em operação desde 2018. Os canais permitem realizar pagamentos sem registrar cada operação individualmente na blockchain; abrir ou fechar um canal pode envolver uma transação on-chain.

- [Wallet of Satoshi](https://www.walletofsatoshi.com/)
- [Phoenix Wallet](https://phoenix.acinq.co/)

### Liquid · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#3-liquid-network)
> [!NOTE]
> Sidechain do Bitcoin criada em 2018 e operada por uma federação de empresas. O L-BTC é usado para movimentar valor e pagar taxas na rede, que também suporta outros ativos. Confidential Transactions podem ocultar valores e tipos de ativo, mas não tornam toda a atividade invisível.
>
> Stablecoin pareada em BRL que roda nativamente na Liquid. Carteiras Liquid suportam DePix sem necessidade de configurações extras. [Saiba mais sobre o DePix ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#6-depix)

- [Blockstream Green](https://blockstream.com/app)
- [AQUA Wallet](https://aqua.net/)
- [SideSwap](https://sideswap.io/)

### Spark · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#4-spark)
> [!NOTE]
> Infraestrutura de pagamentos sobre Bitcoin que usa mecanismos de assinatura distribuída, incluindo FROST. As garantias dependem da implementação, dos operadores participantes e da carteira utilizada.

- [DepixWallet](https://depixwallet.com/)

### Ark · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#5-ark)
> [!NOTE]
> Protocolo de pagamentos que utiliza VTXOs, ou UTXOs virtuais, e rodadas coordenadas. O usuário não precisa administrar um canal Lightning tradicional, mas o funcionamento depende de um servidor ou operador.

*(Experimental / Em desenvolvimento)*

### Monero · [Saiba mais ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Redes-do-Bitcoin:-Guia-Completo#7-monero)
> [!NOTE]
> Criptomoeda com blockchain própria e Proof of Work, usando o algoritmo RandomX. A privacidade é integrada por padrão: assinaturas em anel ocultam qual saída foi gasta, endereços furtivos dificultam identificar o destinatário e RingCT esconde os valores. Os blocos são produzidos, em média, a cada dois minutos. Isso não garante anonimato absoluto: dados externos e metadados de rede ainda podem revelar informações.

- [Monero.com](https://monero.com/)
- [Monerujo](https://www.monerujo.app/)

### Multi-wallet
> [!NOTE]
> Aplicativos que integram múltiplas camadas (On-Chain, Lightning, Liquid) ou diferentes blockchains em uma única interface. Permitem gerenciar contas e sementes independentes, além de frequentemente oferecerem trocas (swaps) entre redes. A conveniência de centralizar a gestão pode trazer trade-offs de complexidade e maior dependência de serviços de roteamento ou terceiros para certas camadas.
- [Satsails](https://www.satsails.com/)
- [Unstoppable](https://unstoppable.money/)
- [Cake Wallet](https://cakewallet.com/)

<!--
### Hardware Wallets
> [!NOTE]
> Dispositivos físicos que armazenam as chaves privadas offline e assinam transações sem expor as chaves a um computador ou celular conectado à internet. A transação é preparada em uma carteira de software (watch-only), enviada ao dispositivo para confirmação e assinatura, e só então é transmitida à rede. A segurança depende do chip seguro (secure element), do firmware e do modelo de comunicação (USB, Bluetooth, QR code, microSD). Firmware fechado amplia a superfície de confiança; firmware aberto permite auditoria independente.

- [Trezor Safe 3](https://trezor.io/pt-br/trezor-safe-3) (R$ 233)
- [Trezor Safe 5](https://trezor.io/pt-br/trezor-safe-5) (R$ 476)
- [Trezor Safe 7](https://trezor.io/pt-br/trezor-safe-7) (R$ 1,072)
- [Ledger Nano S Plus](https://shop.ledger.com/pt/products/ledger-nano-s-plus) (R$ 287)
- [Ledger Nano Gen5](https://shop.ledger.com/pt/pages/ledger-nano-gen5) (R$ 1.049)
- [Ledger Flex](https://shop.ledger.com/pt/pages/ledger-flex) (R$ 1.459)
-->

<h1 align="center" id="comprando">03 | Comprando criptomoedas</h1>

## O perigo

O maior risco ao adquirir criptomoedas através de vias tradicionais com [KYC](#o-que-é-kyc) não é apenas o escrutínio governamental, é a fragilidade da custódia dos seus dados pessoais.

Toda vez que você envia uma foto do seu documento e comprovante de residência para uma corretora ou instituição financeira, você alimenta um banco de dados que, historicamente, se tornará alvo de invasões. No Brasil, vazamentos massivos de CPFs e dados fiscais alimentam diariamente redes de engenharia social, sequestros e golpes direcionados.

**Exemplos históricos:**
- 2021: [“Vazamento pode ser o mais lesivo do Brasil”, segundo especialista ↗](https://www.infomoney.com.br/consumo/223-milhoes-de-cpfs-vazamento-pode-ser-o-mais-lesivo-do-brasil-diz-especialista/) **(Infomoney)**
- 2021: [Base com informações de 223 milhões de brasileiros vendida por R$ 95 mil ↗](https://www.eset.com/blog/pt/miscellaneous/base-com-informacoes-de-223-milhoes-de-brasileiros-e-vendida-por-r-95-mil/) **(ESET)**
- 2026: [PF investiga obtenção ilícita e vazamento de dados da Receita Federal ↗](https://www.gov.br/pf/pt-br/assuntos/noticias/2026/04/policia-federal-investiga-obtencao-ilicita-e-vazamento-de-dados-da-receita-federal) **(Governo)**

O Bitcoin e o Monero funcionam como ferramentas de **autodefesa financeira**. Contudo, ferramentas potentes exigem disciplina: se a entrada (o método de compra) estiver atrelada à sua identidade física, o propósito da privacidade on-chain é anulado logo na origem.

## Como adquirir sem KYC (Peer-to-Peer e Swaps)

Para preservar sua identidade, priorize canais diretos entre pessoas (P2P) ou pontes que não exijam verificação de identidade:

### 1. Peer-to-Peer (P2P)
- [RoboSats](https://learn.robosats.com/) · [Ficha no KYCnot.me ↗](https://kycnot.me/service/robosats): Plataforma de câmbio de bitcoins ponto a ponto sem KYC que funciona exclusivamente no Navegador Tor, liquidando transações pela rede Lightning, com cada ordem sendo realizada por meio de um novo avatar de robô.
- [Bisq](https://bisq.network/) · [Ficha no KYCnot.me ↗](https://kycnot.me/service/bisq): Rede descentralizada de câmbio de bitcoins operada como um aplicativo de código aberto para desktop, na qual as negociações são realizadas diretamente entre os usuários, sem que nenhuma empresa administre o livro de ordens.

### 2. Swaps
- [DePix](https://depix.online/) + [SideSwap](https://sideswap.io/) · [Comprando passo a passo ↗](https://github.com/KindDyu/Nomade-Digital/wiki/Comprando-Bitcoin#depixonline-e-depixswap): Combinação que permite adquirir Reais tokenizados na Liquid Network via Pix sem intermediários centralizados e trocá-los de forma direta e confidencial por Bitcoin.

