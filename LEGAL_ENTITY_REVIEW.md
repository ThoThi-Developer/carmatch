# Revisão da pessoa jurídica no site (matchmotorsbr.com)

Levantamento de 6-dez-2026. **Nenhum texto jurídico foi alterado.** Decisão do Thomas.

## A pergunta

Se a LTDA brasileira for operar o MatchMotors, mudam: quem é o **controlador** dos dados
(LGPD), o **encarregado** (DPO) e o **rodapé**. Hoje o site nomeia só a "ThoThi
Technologies", com "CNPJ a ser registrado", e não nomeia encarregado.

## Onde o site nomeia a empresa

### Página inicial (`index.html`)
| Linha | O que diz |
|---|---|
| 410 | Dados estruturados (JSON-LD): `"publisher": "ThoThi Technologies"`, url thothi.app |
| 889–891 | Selo "Um app da **ThoThi**" (link para thothi.app) |
| 893 | Rodapé: "© 2026 ThoThi Technologies. Todos os direitos reservados. MatchMotors é uma marca da ThoThi Technologies." |

### Termos de Uso (`termos.html`, vigência agosto de 2026)
| Linha | O que diz |
|---|---|
| 323–325 | Cabeçalho: "Vigência: agosto de 2026 · Responsável: ThoThi Technologies" |
| 348, 365, 381, 435, 443, 449, 458, 461, 471, 474, 484, 495, 501, 505, 513 | "ThoThi Technologies" como a parte do contrato (responsabilidade, propriedade, suspensão, limites, alterações) |
| 530 | Foro: comarca de São Paulo, SP |
| 539 | Cartão "Empresa": "ThoThi Technologies · **CNPJ a ser registrado** · São Paulo, SP" |
| 548–552 | Selo "Um app da ThoThi" e "© 2026 ThoThi Technologies" |

### Política de Privacidade (`privacidade.html`, vigência agosto de 2026)
| Linha | O que diz |
|---|---|
| 311–313 | Cabeçalho: "Vigência: agosto de 2026 · Responsável: ThoThi Technologies" |
| 330 | "desenvolvida e operada pela **ThoThi Technologies** (razão social a ser registrada)" |
| 419 | Direito de "peticionar contra o **controlador** perante a ANPD" — o controlador fica implícito (a ThoThi Technologies) |
| 436 | "membros da equipe ThoThi Technologies" (acesso interno) |
| 438 | Notificação de incidente à ANPD |
| 452–465 | Seção 10 "**DPO e contato**": só o e-mail suporte@matchmotorsbr.com e o cartão "ThoThi Technologies · **CNPJ a ser registrado** · São Paulo, SP". **Nenhum encarregado nomeado.** |
| 486 | Foro: comarca de São Paulo, SP |
| 495–499 | Selo e "© 2026 ThoThi Technologies" |

## Fora do site, que muda junto

- **App** (iOS): tela de Termos/Privacidade abre estas páginas (`LegalLinks.swift`).
- **App Store Connect**: vendedor, URL de privacidade e "Privacy Nutrition Label".
- **E-mails**: conferir se o rodapé dos relatórios e dos e-mails transacionais nomeia a empresa (repo do app, `supabase/functions/`) — não conferido neste levantamento.
- **Vigência**: mudar o controlador é alteração material. Os próprios textos prometem
  avisar por e-mail com **30 dias** de antecedência (termos, linha 513; privacidade, linha 475).

## O que decidir

1. Quem opera o MatchMotors: a ThoThi Technologies ou a LTDA brasileira (razão social + CNPJ).
2. Quem é o encarregado (nome ou função + canal) — a LGPD (art. 41) pede a identidade e o contato publicados.
3. Se o foro continua São Paulo, SP.
4. A data da nova vigência, e o aviso de 30 dias às lojas.
