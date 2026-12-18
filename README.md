# Clínica Sorriso Exemplo — site modelo para clínicas

Landing page de arquivo único (`index.html`), sem build e sem dependências para instalar. Serve como modelo para clínicas odontológicas.

## O que tem

- Topo (hero) com nome da clínica, dente em animação e botão de agendamento
- Seções: About, Available Treatments, Our Clinics e Contact Us
- Formulário que abre o WhatsApp com a mensagem pronta
- Animações: aparecer ao rolar (scroll reveal) e parallax no fundo
- Respeita "reduzir movimento" do aparelho
- Responsivo, pensado primeiro para celular

## Estrutura

```
index.html   página completa (CSS e JS dentro do arquivo)
vercel.json  configuração da Vercel
README.md    este arquivo
```

## Como personalizar para uma clínica

Abra o `index.html` e troque:

1. **Nome da clínica**: título do topo (`<h1>`), logo no cabeçalho, seção About e `<title>`.
2. **WhatsApp**: procure por `5500000000000` (link de contato e envio do formulário) e coloque o número com DDI e DDD, só números.
3. **Telefone, endereço, horário e Instagram**: seção Contact Us e seção Our Clinics.
4. **Números do topo**: os três campos `00` (anos, pacientes, tratamentos) com dados reais.
5. **Tratamentos**: cards da seção Available Treatments.
6. **Fotos**: os blocos azuis com "Foto..." são espaços para imagens reais.
7. **Cores**: variáveis no início do CSS (`--ciano`, `--azul`, `--claro`, `--tinta`).

## Publicar na Vercel

**Pelo site**

1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel, clique em *Add New → Project* e importe o repositório.
3. Framework: *Other*. Deixe build e output em branco. Clique em *Deploy*.

**Pela linha de comando**

```bash
npm i -g vercel
vercel        # preview
vercel --prod # produção
```

## Observações

- As animações usam GSAP e ScrollTrigger via CDN (cdnjs), então é preciso internet para elas funcionarem. Sem isso a página continua visível, só sem animação.
- As fontes (Archivo Black e Figtree) vêm do Google Fonts.
