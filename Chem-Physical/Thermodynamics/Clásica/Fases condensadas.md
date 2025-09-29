# Escalas
Para definir el potencial químico de una fase condensada se puede partir de la ley de Raoult o la de Henry. Según esta elección, se define la escala en la que está escrito el potencial químico. 

## Raoult ideal
En la escala de Raoult se utiliza la ley de Raoult que establece que:
$$
\begin{equation*}
p_{i} = p_{i}^{*} x_{i}
\end{equation*}
$$
donde $p_i^*$ es la presión de vapor de la fase condensada pura y $x_i$ la fracción molar del $i$-ésimo componente en la fase condensada. Esta ley se cumple a bajas presiones de vapor y para componentes aproximadamente puros ($x_{i}\to1$). 

Para poder definir el potencial químico de una fase condensada, imaginamos un sistema en el que este se encuentra en contacto con su vapor. Por lo tanto, en equilibrio, puedo igualar sus potenciales químicos. 
$$
\begin{equation*}
\mu_{i}^{vap} = \mu_{i}^{fc}
\end{equation*}
$$
donde $\mu_i^{fc}$ es el potencial químico de la fase condensada correspondiente. Dado a que conocemos como se escribe el potencial químico de un gas ideal ([[Gases - potencial químico]]), la ecuación resulta:
$$
\begin{align*}
\mu_{i}^{fc} &= \mu_{i}^{vap}
= \mu_{i}^{\theta} + RT \ln \frac{p_{i}}{p^{\theta}}
\\
\mu_{i}^{fc} &= \mu_{i}^{\theta} + RT \ln \frac{p_{i}^{*}x_{i}}{p^{\theta}}
\\
\mu_{i}^{fc} &= \mu_{i}^{\theta} + RT \ln \frac{p_{i}^{*}}{p^{\theta}} + RT \ln x_{i}
\end{align*}
$$
El motivo de escribir $p_i$ utilizando la ley de Raoult, es dejar expresado el potencial químico en función de la fracción molar del $i$-ésimo componente en la fase condensada. Además, notamos que $\mu_i^\theta + RT \ln p_{i}^{*}/p^{\theta}$ es el potencial químico del $i$-ésimo componente en otro sistema, un sistema en donde él está puro y solo, en contacto con su vapor. Por lo que podemos escribir:
$$
\begin{equation}
\boxed{
\mu_{i}^{fc} = \mu_{i}^{*} + RT \ln x_{i} \qquad 
\mu_{i}^{*} = \mu_{i}^{\theta} + RT \ln \frac{p_{i}^{*}}{p^{\theta}}
}
\end{equation}
$$
donde $\mu_i^*$ es el potencial químico del vapor en contacto con la fase condensada pura. 

## Henry ideal
Se parte de la ley de Henry, que establece:
$$
\begin{equation*}
p_{i} = K_{i}^{H}(p_{j}) x_{i}
\end{equation*}
$$
donde $K_i^H(p_j)$ es la constante de Henry, la cuál depende de las presiones de vapor de los otros componentes en la mezcla. La ley de Henry es válida para compuestos que estén muy diluidos ($x_{i}\to0$) en la mezcla, luego presenta desviaciones. 
El razonamiento es similar al de Raoult, con lo que se llega a:
$$
\begin{equation}
\boxed{
\mu_{i}^{fc} = \mu_{i}^{\infty} + RT \ln x_{i} \qquad 
\mu_{i}^{\infty} = \mu_{i}^{\theta} + RT \ln \frac{K_{i}^{H}(p_{j})}{p^{\theta}}
}
\end{equation}
$$
donde esta vez, el $\mu_i^\infty$ representa el potencial químico que tendría el $i$-ésimo componente si estuviera en dilución infinita, en una mezcla donde lo que predomina son todo el resto de los componentes $j$. 

## Relación de escalas ideales
Para relacionar ambas escalas en el caso de Raoult y Herny ideales, se parte de las leyes:
$$
\begin{align*}
\text{Raoult } p_{i} &= p_{i}^{*}x_{i} 
\\
\text{Henry } p_{i} &= K_{i}^{H,id}x_{i}
\end{align*}
$$
Asumiendo que estas leyes son válidas para todo el intervalo de $x_i \in [0,1]$, tenemos que:
$$
\begin{equation*}
p_{i}^{*}x_{i} = K_{i}^{H} x_{i} \Rightarrow p^{*}_{i} = K_{i}^{H,id}
\end{equation*}
$$
Esto lleva a que 
$$
\begin{equation*}
\mu_{i}^{*,id} = \mu_{i}^{\theta} + RT \ln \frac{p_{i}^{*}}{p^{\theta}} = 
\mu_{i}^{\theta} + RT \ln \frac{K_{i}^{H,id}}{p^{\theta}} = 
\mu_{i}^{\infty,id} \Rightarrow 
\boxed{
\mu_{i}^{*,id} = \mu_{i}^{\infty,id}
}
\end{equation*}
$$
En mezclas reales, esta relación no suele ser cierta, porque cada ley tiene validez en $x_i$ cercanas a sus estados tipo. Es decir, puro para Raoult e infinitamente diluido para Henry. 

Algo interesante a notar es que si tenemos una solución que cumple la relación lineal:
$$
\begin{equation*}
p_{i} = cte \cdot x_{i} \qquad 
\forall x_{i} \in [0,1]
\end{equation*}
$$
Esta solución sería ideal de Henry y Raoult simultáneamente, ya que tendría validez tanto para $x_i$ cercanos a 1, como debería ser por Raoult, pero también en $x_i$ cercanos a 0, como debería ser por Henry. Si definimos la $p_i^*$ como:
$$
\begin{equation*}
p_{i}^{*} = \lim_{ x_{i} \to 1 } \frac{ \partial p_{i} }{ \partial x_{i} } 
\end{equation*}
$$
tendríamos que $cte = p_i^*$.

Al mismo tiempo, podemos definir la constante de Henry ideal como:
$$
\begin{equation*}
K_{i}^{H,id} = \lim_{ x_{i} \to 0 } \frac{ \partial p_{i} }{ \partial x_{i} } 
\end{equation*}
$$
por lo que también se tendría que $cte=K_{i}^{H,id}$.
## Raoult no ideal
Para el caso no ideal, simplemente se modifica la ley de Raoult de forma tal que ahora se escribe:
$$
\begin{equation}
\boxed{
f_{i} = f_{i}^{*} a_{i}^{R} \qquad 
a_{i}^{R} = x_{i} \gamma_{i}^{R}
}
\end{equation}
$$
de la misma forma que se hizo para el caso de Raoult ideal, pero pensando ahora que mi fase condensada se encuentra en equilibrio con su vapor de fugacidad $f_i$, puede llegarse a que:
$$
\begin{equation}
\boxed{
\mu_{i} = \mu_{i}^{*} + RT \ln a_{i}^{R} \qquad 
\mu_{i}^{*} = \mu_{i}^{\theta} + RT \ln \frac{f_{i}^{*}}{p^{\theta}}
}
\end{equation}
$$
donde $f_i^*$ es la fugacidad del vapor del que se encontraría en equilibrio con el $i$-ésimo componente si este estuviera puro. Debe notarse que en principio, el $\mu_i^{*,id}$ difiere del $\mu_i^*$. 
$$
\begin{equation*}
\mu_{i}^{*} - \mu_{i}^{*,id} = \mu_{i}^{\theta} + RT \ln \frac{f_{i}^{*}}{p^{\theta}} - \mu_{i}^{\theta} + RT \ln p_{i}^{*} = 
RT \ln \varphi_{i}^{*}
\end{equation*}
$$
## Henry no ideal
La ley de Henry no ideal se escribe como:
$$
\begin{equation}
\boxed{
f_{i} = K_{i}^{H}(f_{j}) a_{i}^{H} \qquad 
a_{i}^{H} = x_{i} \gamma_{i}^{H}
}
\end{equation}
$$
si se sigue el mismo razonamiento que para el caso de Raoult ideal, pero considerando que la fase condensada se encuentra en equilibrio con su vapor de fugacidad $f_i$, se llega a:
$$
\begin{equation}
\boxed{
\mu_{i} = \mu_{i}^{\infty} + RT \ln a_{i}^{H} \qquad 
\mu_{i}^{\infty} = \mu_{i}^{\theta} + RT \ln \frac{K_{i}^{H}(f_{j})}{p^\theta}
}
\end{equation}
$$
una vez más, la constante de Henry no ideal y la del caso ideal no son iguales:
$$
\begin{equation*}
\mu_{i}^{\infty} - \mu_{i}^{\infty,id} = 
\mu_{i}^{\theta} + RT \ln \frac{K_{i}^{H}}{p^{\theta}} - \mu_{i}^{\theta} + RT \ln \frac{K_{i}^{H,id}}{p^{\theta}} = 
RT \ln \frac{K_{i}^{H}}{K_{i}^{H,id}}
\end{equation*}
$$
recordando que $K_i^{H,id} = p_i^*$ podemos llegar a:
$$
\begin{equation*}
\mu_{i}^{\infty} - \mu_{i}^{\infty,id} = RT \ln \frac{K_{i}^{H}}{p_{i}^{*}}
\end{equation*}
$$
## Relación de escalas no ideales
Para el caso no ideal, comparando ambas leyes puede obtenerse:
$$
\begin{align*}
\text{Raoult } f_{i}&= f_{i}^{*} \gamma_{i}^{R} x_{i} 
\\
\text{Henry } f_{i} &= K_{i}^{H} \gamma_{i}^{H} x_{i}
\end{align*}
$$
Igualando ambas expresiones:
$$
\begin{equation}
\boxed{
f_{i}^{*} \gamma_{i}^{R} = K_{i}^{H} \gamma_{i}^{H}
}
\end{equation}
$$
En este caso, se puede hallar $f_i^*$ y $K_{i}^{H}$ a partir de un gráfico de fugacidad en función de $x_i$ como:
$$
\begin{align*}
f_{i}^{*} &= \lim_{ x_{i} \to 1 } \frac{ \partial f_{i} }{ \partial x_{i} } 
\\
K_{i}^{H} &= \lim_{ x_{i} \to 0 } \frac{ \partial f_{i} }{ \partial x_{i} } 
\end{align*}
$$
![[Pasted image 20250913131728.png|center|550]]

# Mezclas
Las propiedades de mezclas que nos interesa analizar son $G^{E}$ y $\Delta_{mix}G$ ([[Mezclas]]), ya que a partir de ellas pueden derivarse potenciales químicos, entalpías, entropías, etc. 
### Escala de Raoult
El $\Delta_{mix}G$ puede calcularse como:
$$
\begin{align*}
\Delta_{mix}G = G - \sum_{i} G_{i}^{*}
\end{align*}
$$
podemos recordar que para un compuesto puro, el $G=n\mu$ ([[Integración de Euler#Potenciales termodinámicos]]), por lo tanto, para los componentes puros $G_{i}^{*} = n\mu_{i}^{*}$. Por otro lado, para la mezcla, por Euler, $G=\sum_{i} n_{i} \mu_{i}$
$$
\begin{align*}
\Delta_{mix}G &= \sum_{i} n_{i} \mu_{i} - \sum_{i} n_{i} \mu_{i}^{*} \\
\\
&=\sum_{i} n_{i} (\mu_{i}^{*} + RT \ln a_{i}^{R}-\mu_{i}^{*})
\\
&= RT \sum_{i} n_{i}\ln a_{i}^{R}
\end{align*}
$$
O también podemos escribir:
$$
\begin{equation}
\boxed{
\Delta_{mix}G = RT \sum_{i} n_{i} \ln x_{i} \gamma_{i}^{R}
} 
\end{equation}
$$
El cálculo de $G^{E}$ ([[Mezclas]]):
$$
\begin{align*}
G^{E} &= \Delta_{mix}G-\Delta_{mix}^{id}G 
\\
G^{E} &= 
RT \sum_{i} n_{i} \ln x_{i}\gamma_{i}^{R} - RT \sum_{i} n_{i} \ln x_{i}
\\
G^{E} &= RT\sum_{i} n_{i} \ln \gamma_{i}^{R}
\end{align*}
$$
donde podemos ver que esto tiene la misma estructura que un $G$ dado por integración de Euler:
$$
\begin{equation}
\boxed{
G^{E} = \sum_{i} n_{i} \mu_{i}^{E} \qquad 
\mu_{i}^{E} = RT\ln\gamma_{i}^{R}
}
\end{equation}
$$
### Escala de Henry
Para el caso de la escala de Henry, se tiene que:
$$
\begin{align*}
\Delta_{mix}G &= \sum_{i} n_{i} \mu_{i} - \sum_{i} n_{i} \mu_{i}^{*} \\
\\
&=\sum_{i} n_{i} (\mu_{i}^{\infty} + RT \ln a_{i}^{H}-\mu_{i}^{*})
\\
&= RT \sum_{i} n_{i}(\ln a_{i}^{H} + \mu_{i}^{\infty}-\mu_{i}^{*})
\end{align*}
$$
donde también podemos usar que $\mu_{i}^{\infty}-\mu_{i}^{*} = RT \ln (K_{i}^{H}/f_{i}^{*})$ para expresar:
$$
\begin{equation}
\boxed{
\Delta_{mix}G = \sum_{i} n_{i} \left( RT\ln a_{i}^{H} + RT \ln \frac{K_{i}^{H}}{f_{i}^{*}} \right) = 
\sum_{i} n_{i} (RT\ln a_{i}^{H} + \mu_{i}^{\infty}-\mu_{i}^{*})
}
\end{equation}
$$
Observamos que a diferencia del resultado obtenido por Raoult, aparecen los términos de ambas escalas, lo que suele ser menos práctico.
Notemos que para una mezcla ideal, que sigue la ley $p_i = cte \cdot x_i$, el $\Delta_{mix}^{id}G$ es el mismo ya que:
$$
\begin{align*}
\Delta_{mix}^{id}G = \sum_{i} n_{i}RT (\mu_{i}^{\infty,id} + \ln x_{i}) - \sum_{i} n_{i} RT \mu_{i}^{*,id}
\end{align*}
$$
y como $\mu_{i}^{\infty,id} = \mu_{i}^{*,id}$ se tiene que:
$$
\begin{equation*}
\Delta_{mix}^{id}G = RT \sum_{i} n_{i} \ln x_{i}
\end{equation*}
$$
Para el $G^{E}$ se tiene que:
$$
\begin{align*}
G^{E} &= \Delta_{mix}G-\Delta_{mix}^{id}G
\\
G^{E} &= \sum_{i} n_{i} (RT\ln a_{i}^{H} + \mu_{i}^{\infty}-\mu_{i}^{*}) - \sum_{i} n_{i} RT \ln x_{i}
\\
G^{E} &= \sum_{i} n_{i} \left( RT \ln \frac{K_{i}^{H}}{f_{i}^{*}} + RT \ln \gamma_{i}^{H} \right)
\end{align*}
$$
A diferencia de lo que ocurre para Raoult, no tenemos algo simple como: 
$$
\begin{equation*}
G^{E} \neq \sum_{i} n_{i} RT \ln \gamma_{i}^{H}
\end{equation*}
$$
