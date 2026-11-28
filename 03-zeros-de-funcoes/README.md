# 03 · Zeros de Funções — Atividade Prática 3

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1j_dZqqEsJP3IxCApKYtOnwGo2HL0v-Yt)

Comparação dos métodos da **Bisseção**, **Newton-Raphson** e **Secante** na busca de raízes de quatro funções.
O relatório original está em [`atividade-3-zeros-de-funcoes.html`](atividade-3-zeros-de-funcoes.html).

## 📊 Tabela de resultados

| Função | Método | Valores iniciais | Raiz aproximada | \|f(x)\| final | Iterações |
|--------|--------|------------------|----------------:|---------------:|:---------:|
| $f_1(x) = x^2 - 2$ | Bisseção | $[1{,}0;\ 2{,}0]$ | 1.41421413 | 1.62e-06 | 20 ✅ |
| $f_1(x) = x^2 - 2$ | Newton | $x_0 = 1{,}5$ | 1.41421356 | 4.51e-12 | 3 ✅ |
| $f_1(x) = x^2 - 2$ | Secante | $(1{,}0;\ 2{,}0)$ | 1.41421356 | 8.93e-10 | 5 ✅ |
| $f_2(x) = x^3 - x - 2$ | Bisseção | $[1{,}0;\ 2{,}0]$ | 1.52138042 | 4.27e-06 | 20 ✅ |
| $f_2(x) = x^3 - x - 2$ | Newton | $x_0 = 1{,}5$ | 1.52137981 | 5.89e-07 | 2 ✅ |
| $f_2(x) = x^3 - x - 2$ | Secante | $(1{,}0;\ 2{,}0)$ | 1.52137971 | 7.02e-09 | 6 ✅ |
| $f_3(x) = e^{-x} - x$ | Bisseção | $[0{,}0;\ 1{,}0]$ | 0.56714344 | 2.35e-07 | 20 ✅ |
| $f_3(x) = e^{-x} - x$ | Newton | $x_0 = 0{,}5$ | 0.56714317 | 1.96e-07 | 2 ✅ |
| $f_3(x) = e^{-x} - x$ | Secante | $(0{,}0;\ 1{,}0)$ | 0.56714331 | 2.54e-08 | 4 ✅ |
| $f_4(x) = x^3 - 2x + 2$ | Bisseção | $[-2{,}0;\ -1{,}0]$ | -1.76929188 | 3.52e-06 | 20 ✅ |
| $f_4(x) = x^3 - 2x + 2$ | Newton | $x_0 = -2$ | -1.76929235 | 5.05e-13 | 4 ✅ |
| $f_4(x) = x^3 - 2x + 2$ | Secante | $(-2{,}0;\ -1{,}0)$ | -1.76929228 | 5.59e-07 | 6 ✅ |

## 💡 Observações

- **Newton** convergiu com o menor número de iterações em todos os casos (2 a 4), graças à convergência quadrática.
- **Secante** ficou próxima de Newton (4 a 6 iterações) sem precisar da derivada.
- **Bisseção** sempre convergiu, mas foi a mais lenta (20 iterações), pois reduz o intervalo pela metade a cada passo.

[⬅️ Voltar ao início](../README.md)
