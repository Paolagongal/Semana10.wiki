Welcome to the Semana10 wiki! 

https://app.genmymodel.com/api/projects/_bzDe0P_pEe2JlLbgf0QSMg/diagrams/_bzEF4v_pEe2JlLbgf0QSMg/svg

tenemos una Clase llamada Serie que tiene  relacion de composición con la Clase Persona 
con una multiplicidad de 0 a muchos tanto como en Serie  y Persona
La clase serie tiene una composición de Persona porque las series necesitan si o si de personas que vean las series
mientras las series están en la plataforma pueden tener de 0 a muchas personas que las vean 

La clase persona hace una herencia con las clases actor y director, es una herencia porque manejan los mismos atributos

la clase Episodio tiene una composición con la clase Serie 
porque la Series necesitan de los episodios para ser series 
y va de una serie a muchos episodios  



la clase Categoría tiene una asociación con la clase Serie las series pueden tener categorías terror, drama etc
y la multiplicidad es de 0  a muchas categorías como de 0 a muchas Series 

Serie tiene una composición de la clase Plataforma porque las Series necesitan de plataformas para que las personas puedan verlas 
y tiene una multiplicidad de 1 serie a muchas personas 

y plan tiene una agregación de plataforma porque plan necesita de plataforma para que la gente pueda comprarlos 
pero si no hay planes las series podrían ser gratuitas y es de una plataforma a muchos planes  

