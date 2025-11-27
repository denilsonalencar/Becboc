# Becboc
Análise grafica
# Bot de Análise de Padrões para BecBoc
# Versão inicial – focada em detectar sequências, repetições e tendências simples.

import statistics

class BecBocAnalyzer:
    def __init__(self, dados):
        self.dados = dados  # Lista de números

    def ultima_sequencia(self):
        seq = [self.dados[-1]]
        for i in range(len(self.dados)-2, -1, -1):
            if self.dados[i] == seq[0] - (len(seq)):
                seq.insert(0, self.dados[i])
            else:
                break
        return seq

    def repeticoes(self):
        rep = {}
        for n in self.dados:
            rep[n] = rep.get(n, 0) + 1
        return rep

    def tendencia(self):
        if len(self.dados) < 3:
            return "Poucos dados para tendência"
        if self.dados[-1] > self.dados[-2] > self.dados[-3]:
            return "Tendência de alta"
        elif self.dados[-1] < self.dados[-2] < self.dados[-3]:
            return "Tendência de baixa"
        else:
            return "Sem tendência clara"

    def resumo(self):
        return {
            "Última sequência": self.ultima_sequencia(),
            "Repetições": self.repeticoes(),
            "Tendência": self.tendencia(),
            "Média": statistics.mean(self.dados),
            "Maior": max(self.dados),
            "Menor": min(self.dados)
        }

# Exemplo de uso
if __name__ == "__main__":
    dados = [1,2,3,3,4,5,6,6,7,8,9]
    bot = BecBocAnalyzer(dados)
    print(bot.resumo())
    
