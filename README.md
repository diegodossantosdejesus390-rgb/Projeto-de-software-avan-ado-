# Projeto-de-software-avan-ado-
Trabalho de projeto de software para a faculdade 
import datetime

class LoteMilho:
    def __init__(self, id_lote, fazenda, variedade):
        self.id_lote = id_lote
        self.fazenda = fazenda
        self.variedade = variedade
        self.data_colheita = datetime.date.today()
        self.status = "Armazenado"

    def registrar_rastreabilidade(self):
        return f"Lote: {self.id_lote} | Origem: {self.fazenda} | Grão: {self.variedade} | Colheita: {self.data_colheita}"

# Simulação de uso do sistema pelo time de operações
if __name__ == "__main__":
    # Criando novos lotes conforme a demanda da nova safra
    lote01 = LoteMilho("MILHO-2024-001", "Fazenda RIADO", "Híbrido K9")
    lote02 = LoteMilho("MILHO-2024-002", "Fazenda WOPA", "Transgênico T1")

    print("--- Sistema de Rastreabilidade de Safra ---")
    print(lote01.registrar_rastreabilidade())
    print(lote02.registrar_rastreabilidade())
