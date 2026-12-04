<p align="center">
  <img src="telas/simbolo.png" width="72" alt="" />
</p>

<h1 align="center">MetaRH</h1>

<p align="center">
  Gestão de pessoas da contratação ao desligamento.<br />
  <a href="https://metarh.vercel.app"><strong>metarh.vercel.app</strong></a>
</p>

<p align="center">
  <img src="telas/inicio.png" width="860" alt="Tela inicial do MetaRH com indicadores do quadro, funil de recrutamento e pendências" />
</p>

Comecei o MetaRH porque o RH de uma empresa pequena costuma viver espalhado: a vaga numa
planilha, os documentos da admissão no e-mail, o ponto em papel, as férias combinadas no
WhatsApp. No MetaRH cada pessoa tem uma ficha só, e tudo o que acontece com ela fica ali, do
primeiro contato como candidato até o último dia na empresa.

Este repositório é a vitrine do projeto: telas, funcionalidades e como o sistema foi pensado.
O código é privado.

## Do candidato ao desligamento

**Recrutamento.** Vagas abertas, candidatos andando por etapa (triagem, entrevista com o RH,
com o gestor, teste e proposta) e o parecer de cada entrevistador guardado no candidato.

**Admissão.** Quando o candidato é contratado, a ficha nasce sozinha com os dados que já
existiam. O RH acompanha um checklist com documentos, exame admissional e envio ao eSocial.

**Cadastro.** Contrato, dependentes, documentos e histórico de cada colaborador. Salário e
dados bancários ficam separados, e o gestor não tem acesso a eles.

**Ponto eletrônico.** O colaborador marca pelo celular, com a hora do servidor (não a do
aparelho) e localização opcional. Pede ajuste quando esquece uma marcação. No fim do mês o RH
envia o espelho de ponto e o colaborador assina pelo próprio sistema.

<table>
  <tr>
    <td width="68%"><img src="telas/gestao-ponto.png" alt="Gestão do ponto da equipe no mês" /></td>
    <td><img src="telas/ponto-celular.png" alt="Marcação de ponto pelo celular" /></td>
  </tr>
</table>

**Férias e ausências.** Saldo de férias calculado por período aquisitivo, atestados e licenças.
O pedido passa primeiro pelo gestor e depois pelo RH.

**Assinatura eletrônica.** Contratos, termos e outros documentos vão para assinatura dentro do
MetaRH. Cada assinatura registra data, hora, IP e o hash do arquivo, e o documento enviado não
pode mais ser trocado.

<p align="center">
  <img src="telas/assinaturas.png" width="760" alt="Criação de um documento para assinatura com campos do colaborador" />
</p>

**Portal do colaborador.** Cada pessoa vê as próprias pendências (um documento para enviar, um
exame para agendar), os treinamentos que precisa fazer e os avisos do RH.

<p align="center">
  <img src="telas/portal.png" width="760" alt="Portal do colaborador com pendências abertas" />
</p>

**Saúde ocupacional.** Exames ocupacionais (NR-7) e entregas de EPI (NR-6), com aviso de quem
está sem ASO ou com exame vencendo. Os dados de saúde só aparecem para o RH e para o próprio
colaborador.

**Avaliação e benefícios.** Ciclos de avaliação de desempenho com metas, e benefícios lançados
por colaborador com a parte paga pela empresa.

**Relatórios.** Evolução do quadro, turnover, absenteísmo, custo por setor e férias que estão
para vencer, com exportação em CSV.

<p align="center">
  <img src="telas/relatorios.png" width="760" alt="Relatórios gerenciais com quadro, turnover e custo por setor" />
</p>

**Desligamento.** O pedido passa pela aprovação da diretoria, o RH segue um checklist de saída
e o sistema mostra uma prévia da rescisão (saldo de salário, aviso, 13º, férias e FGTS).

<p align="center">
  <img src="telas/desligamento.png" width="760" alt="Desligamento com aprovação da diretoria, checklist de saída e prévia da rescisão" />
</p>

## Quem vê o quê

O acesso segue a hierarquia da empresa. O colaborador vê o que é dele, o gestor vê a própria
equipe, o RH vê todo mundo e a diretoria aprova o que precisa de aprovação. Essa regra fica no
banco de dados, então não depende de esconder um botão na tela.

## No celular

O MetaRH pode ser instalado como app no Android e no iPhone, direto do navegador. Abre em tela
cheia e mostra uma tela própria quando a internet cai.

## Modo escuro

<p align="center">
  <img src="telas/inicio-escuro.png" width="860" alt="Tela inicial no modo escuro" />
</p>

## Como foi feito

- React 19 com TanStack Start, renderizado no servidor
- Tailwind CSS e shadcn/ui
- Supabase (Postgres com Row Level Security, login e arquivos)
- Hospedado na Vercel, com servidor e banco em São Paulo

Todas as telas acima usam dados de exemplo.

---

© 2026 Gustavo Fernandes. Todos os direitos reservados.
