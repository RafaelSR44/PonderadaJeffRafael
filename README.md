# Ponderada: um Transformer para o abM

**Nome:** Rafael Santana Rodrigues
**Matrícula:** A2025.1A.0288

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

---

## O que fazer (apague esta seção na entrega, se quiser)

1. **Implemente os TODO**, sem mudar nada fora deles:
   - `modelo.py`: `codificacao_posicional`, `AtencaoMultiCabeca.forward` e `BlocoEncoder.forward`;
   - `analise.py`: `regra_da_maioria` e `teste_de_troca`.

   Não use `nn.MultiheadAttention`, `nn.TransformerEncoder` nem `F.scaled_dot_product_attention`.
   O `abm.py` vem pronto e não deve ser alterado.
2. **Rode os testes** até todos passarem: `python -m pytest testes -q`.
3. **Rode o notebook** `ponderada.ipynb` com a sua matrícula, do início ao fim (*Run All*), sem mudar os
   hiperparâmetros. Ele leva alguns minutos em CPU e grava `resultados.json`.
4. **Preencha o caderno** (`caderno.html`, no drive da turma). **Baixe o arquivo** e abra no navegador (Chrome,
   Edge ou Firefox): a pré-visualização do Drive mostra só o código. Use sempre o mesmo computador e o mesmo
   navegador, porque o que você escreve fica guardado nele. No fim, clique em *Baixar PDF* e salve como
   `caderno.pdf` na raiz do repositório.

## Entrega

O link deste repositório no GitHub, com:

- `modelo.py` e `analise.py` implementados;
- `ponderada.ipynb` executado, com as saídas;
- `resultados.json`;
- `caderno.pdf`;
- este README com nome, matrícula e o comando dos testes.

## Resposta para a pergunta no Card do Adalove

Só em parte. Na minha variante (gap 5, 4 símbolos, uma seed por modelo), com sequências de 16 símbolos os três
modelos empatam: o Transformer (17.444 parâmetros) acerta 1,0, a RNN simples (13.028 parâmetros) também acerta
1,0 e a LSTM (16.100 parâmetros) acerta 0,9985, em todas as faixas de distância entre a letra pedida e o fim da
sequência, contra 0,25 do acaso e 0,3865 da regra da maioria. A diferença só aparece com sequências de 40
símbolos, em que a RNN simples cai para 0,261, no nível do acaso, enquanto o Transformer continua em 1,0 em todas
as faixas de distância, com parâmetros da mesma ordem e os mesmos dados, épocas e taxa de aprendizado. Os mapas de
atenção e o teste de troca mostram como o Transformer resolve: na segunda camada, o M dá 0,98 e 0,87 do peso à
letra pedida nas duas cabeças, quando a atenção uniforme seria 0,0625, e trocar essa letra faz a resposta seguir a
troca em 100% dos casos, enquanto trocar a vizinha não muda nenhuma resposta.

Isso sustenta que o Transformer é melhor que a RNN simples em sequências longas, mas não que ele seja melhor que
uma RNN em geral, porque a LSTM, que também é recorrente, chega a 0,9995 com 40 símbolos. Os números também não
sustentam que a RNN simples falhe por não conseguir carregar a informação por muitos passos: com 40 símbolos, a
acurácia dela fica entre 0,24 e 0,28 em todas as faixas de distância, até quando a letra pedida está perto do fim,
e abaixo da regra da maioria (0,338), o que sugere uma falha de treino com estes hiperparâmetros, e não um limite
de memória, algo que o notebook não permite separar. Além disso, o resultado vem de uma seed por modelo, de uma
única variante e dos mesmos hiperparâmetros para todas as arquiteturas, sem ajuste para cada uma, então outra seed
poderia mudar o resultado da RNN simples. Por fim, nem o próprio Transformer resolve o abM em qualquer posição:
treinado com o M só antes da posição 11, ele cai para 0,246 com o M em posições novas, e como esse teste não foi
feito com as RNNs, também não dá para comparar os modelos nesse ponto.

