# semana2-python
Tarefa da segunda semana do curso de Python
# 1. Crie uma lista vazia chamada my_list
my_list = []

# 2. Adicione os seguintes elementos à my_list: 10, 20, 30, 40
my_list.extend([10, 20, 30, 40])

# 3. Insira o valor 15 na segunda posição da lista (índice 1)
my_list.insert(1, 15)

# 4. Estenda my_list com outra lista: [50, 60, 70]
my_list.extend([50, 60, 70])

# 5. Remova o último elemento de my_list
my_list.pop()

# 6. Classifique my_list em ordem crescente
my_list.sort()

# 7. Encontre e imprima o índice do valor 30 em my_list
index_30 = my_list.index(30)
print("O índice do valor 30 é:", index_30)
