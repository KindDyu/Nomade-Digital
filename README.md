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

**Custodial (Centralizado):** Uma empresa guarda as chaves privadas por você, como se fosse um banco tradicional. É prático: se esquecer a senha, pode recuperar a conta. Mas você não tem controle total. Se a empresa falir, sofrer um ataque ou ser forçada a congelar sua conta, você perde o acesso imediato ao seu dinheiro.

> [!IMPORTANT]
> **"Not your keys, not your coins"** *(Se não são suas chaves, não são suas moedas).*

**Não-Custodial (Soberano):** Você é o único dono das chaves privadas. Nenhuma empresa, governo ou terceiro pode congelar, confiscar ou impedir suas transações. Total liberdade, mas também total responsabilidade: se perder as 12/24 palavras de recuperação (seed phrase), não há suporte para reaver o saldo.

> [!CAUTION]
> **Regras de ouro para sua seed phrase (palavras de recuperação):**
> - **NUNCA** tire fotos, prints ou salve em serviços online (Google Drive, iCloud, etc.).
> - **NUNCA** digite suas palavras em computadores ou celulares.
> - **NUNCA** envie ou compartilhe com ninguém — até mesmo equipes de suporte legítimas não precisam disso.
> - Guarde anotado em papel resistente ou, preferencialmente, gravado em uma placa de aço.

---

## Conectividade: Hot Wallet vs. Cold Wallet

**Hot Wallet (Carteira Quente):** Aplicativos ou extensões de navegador que conectam à internet. Oferecem agilidade para transações diárias, mas ficam expostos a vírus, malwares e invasões no sistema operacional.

> [!TIP]
> **Uso recomendado:** Pequenas quantias, despesas cotidianas e pagamentos instantâneos (como na Lightning Network).

**Cold Wallet (Carteira Fria):** Dispositivos físicos ou métodos que mantêm as chaves privadas 100% isoladas da internet, como hardware wallets dedicados ou computadores air-gapped. As transações são assinadas offline antes de serem enviadas à rede.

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

## O PERIGO

> [!CAUTION]
> Quando você compra criptomoedas através de uma corretora que pede seu documento e comprovante de residência, você não está apenas dando seus dados, está **entregando a chave da sua identidade digital**.
>
> **O que acontece:**
> - Seus documentos vão para um banco de dados centralizado.
> - Esse banco de dados será invadido (e já foi invadido várias vezes).
> - Seus CPFs serão vendidos e usados em golpes, sequestros e fraudes.
>
> **A solução?** Compre criptomoedas diretamente de outras pessoas ou através de swaps descentralizados, nesse caso, você paga com Bitcoin ou Monero e não precisa entregar seus documentos.
>
> **Exemplos reais:**
> 
> > **Vazamento pode ser o mais lesivo do Brasil”, segundo especialista**
> > 
> > Especialistas (como a PSafe) alertaram que o vazamento com **223,74 milhões de CPFs** — incluindo pessoas já falecidas — poderia ser **o mais lesivo da história do Brasil**, pois expõe dados como nome, data de nascimento, e ainda está associado a uma base maior com foto, endereço, telefone, score de crédito, salário e benefícios do INSS. A Serasa negou ser a fonte; a Secretaria Nacional do Consumidor abriu investigação.
> 
> — [Infomoney, 2021 ↗](https://www.infomoney.com.br/consumo/223-milhoes-de-cpfs-vazamento-pode-ser-o-mais-lesivo-do-brasil-diz-especialista/)
> 
> > **Base com informações de 223 milhões de brasileiros vendida por R$ 95 mil**
> > 
> > A base com dados de **223 milhões de brasileiros** foi anunciada à venda em fórum de hackers por **0,3 bitcoin (≈ R$ 95 mil)**. O vendedor alegou que os dados vieram do sistema do **Poupatempo** (SP), versão negada pela Prodesp. Uma amostra gratuita de 10 milhões de registros (com duplicados) foi liberada para atrair compradores; o pacote completo trazia e-mail, WhatsApp, celular e endereço por CPF.
> 
> — [ESET, 2021 ↗](https://www.eset.com/blog/pt/miscellaneous/base-com-informacoes-de-223-milhoes-de-brasileiros-e-vendida-por-r-95-mil/)
> 
> > **PF investiga obtenção ilícita e vazamento de dados da Receita Federal**
> > 
> > A **Polícia Federal** deflagrou a **Operação Exfil (Dataleaks)**, autorizada por Alexandre de Moraes no inquérito das fake news, para investigar a **obtenção ilícita e venda de dados fiscais sigilosos** da Receita Federal e do Coaf de autoridades (ministros do STF, PGR e familiares). Três servidores da Receita e um do Serpro foram presos; o principal alvo, o empresário **Marcelo Paes Fernandez Conde**, pagava ~R$ 4,5 mil em espécie por lista de acessos.
> 
> — [Governo, 2026 ↗](https://www.gov.br/pf/pt-br/assuntos/noticias/2026/04/policia-federal-investiga-obtencao-ilicita-e-vazamento-de-dados-da-receita-federal)

## Comprando Bitcoin via Depix e DepixSwap

> [!WARNING]
> **Aviso de privacidade (Soft-KYC):**
> Este método não exige envio de fotos de documentos (selfie), mas **utiliza seu CPF e a chave Pix bancária para validação**. Isso significa que a operadora do swap sabe quem é você. É uma excelente porta de entrada pela praticidade, mas **não garante anonimato total**. Para compras 100% anônimas e sem vínculo com seu CPF, utilize plataformas P2P descentralizadas como [RoboSats ↗](https://learn.robosats.com/) ([Verifique o nível de privacidade no KYCnot.me ↗](https://kycnot.me/service/robosats)) ou [Bisq ↗](https://bisq.network/) ([Verifique o nível de privacidade no KYCnot.me ↗](https://kycnot.me/service/bisq)).

---

### Etapa 1: Cadastro e Validação na Depix.Online

1. Acesse o site oficial da [**Depix.Online ↗**](https://depix.online/).
2. Insira seu **CPF ou CNPJ**:
   - Caso seja seu primeiro acesso, surgirá o aviso: *"Cliente não encontrado ou não verificado"*.
   - Clique em **Criar conta** para prosseguir.
3. **Validação bancária:**
   - Confirme seus dados e aceite os termos de uso.
   - O sistema gerará uma cobrança Pix de **R$ 1,00** para validação de titularidade da conta bancária.
   - Realize o pagamento pelo aplicativo do seu banco.
4. **Período de liberação:**
   - Após a confirmação, o sistema leva **24 horas** para autorizar o documento para swaps.
   - Assim que o prazo expirar e o status constar como liberado, avance para a próxima etapa.

---

### Etapa 2: Executando o Swap na DepixSwap

1. Acesse o site da [**DepixSwap ↗**](https://depixswap.com/).
2. **Verificação no atendimento:**
   - Clique no ícone de chat (💬) no canto da tela e selecione a opção **"Verificar CPF/CNPJ"**.
   - O assistente virtual (Dex) solicitará o documento. Digite o mesmo CPF/CNPJ validado na Etapa 1.
   - Ao receber a confirmação de documento liberado, feche a janela de chat.
3. **Iniciando a compra:**
   - Digite o valor em Reais que deseja converter.
   - Insira o **endereço da sua carteira** de destino (certifique-se de que a rede selecionada coincide com a carteira informada: On-Chain, Lightning ou Liquid).
   - Insira novamente o seu CPF/CNPJ cadastrado para geração da ordem.
4. **Pagamento:**
   - Copie o código Pix exibido na tela.
   - Realize o pagamento em até **15 minutos** (a chave expira após esse período).
   - Guarde o **ID da transação** exibido na tela para o caso de precisar de suporte.
5. **Recebimento:**
   - Assim que a rede bancária compensar o Pix, a transação é processada e os satoshis são enviados diretamente para a sua carteira.

---

> [!TIP]
> **Dica de privacidade:**
> Como este método vinculou seu CPF à transação, evite usar esse mesmo endereço de carteira para receber fundos que você deseja manter estritamente anônimos. Se desejar quebrar o rastro dessa compra, considere enviar os fundos posteriormente para uma carteira de [Monero](#monero--saiba-mais-) ou utilizar técnicas de CoinJoin.
