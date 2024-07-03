# Cadastro de medicamentos

**Como** administrador do sistema de gestão hospitalar, 

**Quero** realizar o cadastro estruturado de medicamentos, 

**Para que** eu possa garantir a padronização das informações e evitar inconsistências nos registros de medicamentos e princípios ativos.

# Critérios de Aceitação

O sistema deve permitir o cadastro de medicamentos com os seguintes campos obrigatórios:

Nome do medicamento Combinação de princípios ativos (seleção a partir de um cadastro pré-existente) Concentração de cada princípio ativo Unidade de medida de cada princípio ativo Forma de apresentação Via de administração Indicação se é um medicamento controlado Nomes similares do medicamento

O sistema deve permitir a busca de medicamentos utilizando pelo menos os seguintes critérios:

Nome do medicamento Princípio ativo Forma de apresentação Via de administração

O sistema deve garantir que a denominação dos princípios ativos seja padronizada conforme a Denominação Comum Brasileira (DCB).

O sistema deve alertar o usuário em caso de tentativa de cadastro de um medicamento já existente.

O sistema deve permitir a edição e exclusão de medicamentos já cadastrados.

# Cenários 

## Cenário 1: Cadastro de um novo medicamento

# Descrição dos Campos
## Detalhamento dos Campos:

   Nome do Medicamento

     Tipo: Texto 
     Tamanho: 100 caracteres
     Máscara: Não aplicável
     Hint: "Informe o nome comercial do medicamento"
 
   
   Princípios Ativos 

     Tipo: Multi-seleção
     Tamanho: - 
     Máscara: Não aplicável
     Hint: "Selecione os princípios ativos do medicamento"


      Campos internos:


         Princípio Ativo

           Tipo: Seleção a partir de um cadastro pré-existente
           Tamanho: -
           Máscara: Não aplicável
           Hint: "Selecione o princípio ativo"

         Concentração
           Tipo: Numérico
           Tamanho: 10 caracteres
           Máscara: 99.99
           Hint: "Informe a concentração do princípio ativo"

         Unidade de Medida
           Tipo: Seleção
           Tamanho: -
           Máscara: Não aplicável
           Hint: "Selecione a unidade de medida"
      
   Forma de Apresentação

     Tipo: Seleção
     Tamanho: -
     Máscara: Não aplicável
     Hint: "Selecione a forma de apresentação"
   
   Via de Administração

     Tipo: Seleção
     Tamanho: -
     Máscara: Não aplicável
     Hint: "Selecione a via de administração"
   
   Medicamento Controlado

     Tipo: Checkbox
     Tamanho: -
     Máscara: Não aplicável
     Hint: "Marque se o medicamento é controlado"
   
   Nomes Similares

     Tipo: Texto
     Tamanho: 255 caracteres
     Máscara: Não aplicável
     Hint: "Informe nomes similares do medicamento"
