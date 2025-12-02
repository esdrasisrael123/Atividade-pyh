#Atividade Phy
vendas = (150, 0, None, 300, 50, 10, 1200, "CANCELADA", 55) 
Taxa = (0.9)  

def calcular_faturamento(lista_de_vendas): 
    faturamento_total = 0 
    for valor in lista_de_vendas: 
        if valor is None or (isinstance(valor, str) and valor.upper() == 'CANCELADA'): return False 
    try:
        num = float(valor)
        return num > 0
    except ValueError:
        return False 
    def aplicar_desconto(valor_bruto:(int,float,str)) -> float: 
        return (valor_bruto)*taxa 
    print("Vendas:", vendas) 
    
    faturamento_imperativo = 0.0
for valor_bruto in vendas:
    if eh_venda_valida(valor_bruto): # type: ignore
        faturamento_imperativo += aplicar_desconto(valor_bruto) # type: ignore

print("Faturamento Final (Imperativo): R$ {faturamento_imperativo:.2f}")

