Welcome to the RRRRRRR-Jacobian wiki!

\documentclass[11pt,letterpaper]{article}
\usepackage[english]{babel}
\usepackage[utf8x]{inputenc}
\usepackage[T1]{fontenc}
\usepackage{array}
\usepackage{times}
\usepackage{mathrsfs}
\usepackage{graphicx}
\usepackage{mathtools}
\usepackage[usenames, dvipsnames]{color}
\usepackage{listings}
\usepackage{float}
\usepackage{imakeidx}
\usepackage{color} %red, green, blue, yellow, cyan, magenta, black, white
\definecolor{mygreen}{RGB}{28,172,0} % color values Red, Green, Blue
\definecolor{mylilas}{RGB}{170,55,241}
\definecolor{anti-flashwhite}{rgb}{0.95, 0.95, 0.96}
\definecolor{bleudefrance}{rgb}{0.19, 0.55, 0.91}

\usepackage{hyperref}
\hypersetup{
    colorlinks=true,
    linkcolor=black,
    filecolor=magenta,      
    urlcolor=bleudefrance,
}


\lstset{language=Matlab,%
    %basicstyle=\color{red},
    breaklines=false,%
    morekeywords={matlab2tikz},
    keywordstyle=\color{blue},%
    morekeywords=[2]{1}, keywordstyle=[2]{\color{black}},
    identifierstyle=\color{black},%
    stringstyle=\color{mylilas},
    commentstyle=\color{mygreen},%
    showstringspaces=false,%without this there will be a symbol in the places where there is a space
    %numbers=left,%
    numberstyle={\tiny \color{black}},% size of the numbers
    numbersep=6pt, % this defines how far the numbers are from the text
    emph=[1]{for,end,break},emphstyle=[1]\color{blue}, %some words to emphasise
    %emph=[2]{word1,word2}, emphstyle=[2]{style},    
}

\begin{document}
\begin{titlepage}
	\centering
	\includegraphics[scale=1]{LogoUDEM.jpg}\par\vspace{1.5cm}
	{\Large Universidad de Monterrey \par}
	\vspace{.5cm}
	{\normalsize División de Ingeniería y Tecnologías \par}
	\vspace{.5cm}
	{\normalsize Departamento de Ingeniería \par}
	\vspace{1.5cm}
	{\normalsize \textbf{Reporte de obtención de Jacobiano, para análisis de velocidades} \par}
	\vspace{1.5cm}
    
\begin{center}
    \begin{tabular}{| l | l | l |}
    \hline
    IN-4821 Robótica Avanzada & Didier de la Mora & 290593  \\ \hline
    Profesor: Dr. Hussein de la Torre & Teresa Peña & 243696  \\ \hline
    \end{tabular}
\end{center}

	\vfill

% Bottom of the page
	{\normalsize San Pedro Garza García, N.L. \today\par}
\end{titlepage}

\newpage

\tableofcontents

\newpage

\section{Resumen}
Con el manipulador de 7 grados de libertad trabajado en los reportes anteriores, encontrar el Jacobiano para análisis de velocidades. Encontrar la velocidad instantánea del efector final cuando las velocidades angulares son:

\begin{equation}
\label{velocidadAngular}
\begin{bmatrix}
\dot{q_1}\\
\dot{q_2}\\
\dot{q_3}\\
\dot{q_4}\\
\dot{q_5}\\
\dot{q_6}\\
\dot{q_7}\\
\end{bmatrix}
=
\begin{bmatrix}
{3\frac{rad}{s}}\\
{2\frac{rad}{s}}\\
{9\frac{rad}{s}}\\
{8\frac{rad}{s}}\\
{5\frac{rad}{s}}\\
{4\frac{rad}{s}}\\
{7\frac{rad}{s}}\\
\end{bmatrix}
\end{equation}

Para cuando la posición angular es

\begin{equation}
\label{posicionAngular}
\begin{bmatrix}
{q_1}\\
{q_2}\\
{q_3}\\
{q_4}\\
{q_5}\\
{q_6}\\
{q_7}\\
\end{bmatrix}
=
\begin{bmatrix}
{70^\circ}\\
{20^\circ}\\
{-30^\circ}\\
{60^\circ}\\
{-15^\circ}\\
{75^\circ}\\
{10^\circ}\\
\end{bmatrix}
\end{equation}
\section{Introducción}
El modelo cinemático de un robot busca las relaciones entre las variables articulares y la posición y orientación del robot. En esta relación no se tienen en cuenta las fuerzas o pares que actúan sobre el robot. Sin embargo para la cinemática de un robot también es necesario saber la relación entre las velocidades de las coordenadas articulares y las de la posición y orientación del extremo, es decir, el efecto que un movimiento diferencial de las variables de las articulaciones tiene sobre las variables en el espacio de la tarea. Esta relación está definida por el modelo diferencial expresado en la matriz Jacobiana. Esta relaciona el vector de velocidades articulares $(\dot{q}_1,\dot{q}_2,\dot{q}_n)$ con otro vector de velocidades expresado en un espacio distinto. Ésa puede ser, por ejemplo, la relación con las velocidades de la localización del extremo del robot expresada por la posicion y orientación, esta es la Jacobiana analítica. Otra opcion es relacionar las velocidades articulares, con los vectores de velocidad linear y angular $(v_x,v_y,v_z,w_x,w_y,w_z)$con que se mueve el extremo del robot. Esta última relación se obtiene con la Jacobiana geométrica \cite{barrientos2007fundamentos}. Este vector de 6 elementos es también conocido como velocidad espacial. 
\subsection{Jacobiana analítica}
Si se conoce  la posición y orientación del efector final, la Jacobiana analítica relaciona las velocidades articulares $(\dot{q}_1,\dot{q}_2,\cdot\cdot\cdot\dot{q}_n)$ con las velocidades de localización del extremo del robot. Para resolver esto, se diferencía las ecuaciones que resuelven la cinemática directa. Esto puede ser representado de forma matricial como:

\begin{equation}
\label{jacobianaanalita}
\begin{bmatrix}
\dot{x}\\
\dot{y}\\
\dot{z}\\
\dot{\phi}\\
\dot{\theta}\\
\dot{\psi}\\
\end{bmatrix}
=\textbf{J}_a\cdot
\begin{bmatrix}
\dot{q}_1\\
\\
\vdots\\
\vdots\\
\\
\dot{q}_n\\
\end{bmatrix}
con
 \begin{bmatrix}
  \frac{\partial f_x}{\partial q_1} &  \cdots  &\frac{\partial f_x}{\partial q_n} \\
  \vdots   & \ddots & \vdots  \\
  \frac{\partial f_{\psi}}{\partial q_1}  & \cdots & \frac{\partial f_{\psi}}{\partial q_n}
 \end{bmatrix}
\end{equation}
 
\subsection{Jacobiana geométrica}
Esta trabaja con la relación entre las velocidades articulares y la velocidad lineal (v) y angular (w) del extremo del robot.

La velocidad lineal del extremo está dada por las derivadas respecto del tiempo de las coordenadas $(x,y,z)$ del extremo del robot.

\begin{equation}
v_x=\frac{dx}{dt}=\dot{x}=\dot{p}_x
\newline
v_y=\frac{dy}{dt}=\dot{y}=\dot{p}_y
\newline
v_z=\frac{dz}{dt}=\dot{z}=\dot{p}_z
\newline
\end{equation}

La relación de la velocidad lineal del extremo $(v_x,v_y,v_z)$ con las velocidades articulares $(\dot{q}_1,\dot{q}_2,\cdot\cdot\cdot\dot{q}_n)$ es la misma que la de $(\dot{x},\dot{y},\dot{z})$ de la Jacobiana analítica y puede ser obtenida a partir del vector $\textbf{p}=(p_x,p_y,p_z)$ de la matriz de transformación homogénea.

Existen diferentes procedimientos que permiten la obtención numérica de la Jacobiana a partir de la información contenida en las matrices $^{i-1}A_1$ que definen el modelo cinemática. 
El siguiente procedimiento de obtención de la Jacobiana se basa en la propagación de las velocidades. Este método permite obtener las columnas de la matriz Jacobiana geométrica que relaciona las velocidades articulares con las velocidades lineales y angulares del extremo del robot, medidas con respecto del sistema de base, a partir de las matrices $^{i-1}A_1$.

Se denomina $0^z_i$ al vector unitario orientado según el eje de la articulación $i+1$, definido en el sistema de coordenadas de la base del robot ${S_0}$

Las matrices $^{i-1}A_i=\begin{bmatrix}
^{i-1}n_i & ^{i-1}o_i & ^{i-1}a_i & ^{i-1}p_i\\
0 & 0 & 0 & 1
\end{bmatrix}$
contienen la información de los vectores directores y origen del sistema ${S_i}$ en la base ${S_{i-1}}$. Por lo tanto, la matrix $^0A_i=\begin{bmatrix}
^0n_i & ^0o_i & ^0a_i & ^0p_i\\
0 & 0 & 0 & 1
\end{bmatrix}$
contendrá la información de los vectores directores y origen del sistema ${S_i}$ en la base ${S_0}$. De modo que $^0z_i$ estará definido por los tres primeros elementos de la tercera columna de $^0A_i$ (Cuando es $^0A_0$ la matriz identidad $^0z_0$ sera el vector (0,0,1)).

\begin{equation}
^0z_i=^0A_i(1:3,3)
\end{equation}

Donde la notación $(i:j,k)$ indica los elementos $i$ a $j$ de la columna $k$.
Se denominará $^ip_n$ al vector que va desde el origen del sistema ${S_i}$ hasta el extremo del robot (origen del sistema ${S_n}$) expresado en el sistema de la base del robot ${S_0}$.

Puesto que la cuarta columna de $^0A_n$ contiene las coordenadas del extremo del robot en el sistema ${S_0}$ y la cuarta columna de $^0A_i$ contiene las coordenadas del origen del sistema ${S_i}$ en el sistema ${S_0}$, $^ip_n$ se obtendrá restando las cuartas columnas de $^0A_n$ y $^0A_i$

\begin{equation}
^ip_n=^0A_n(1:3,4)-^0A_i(1:3,4)
\end{equation}

Definidos los vectores $^0z_i$ y $^ip_n$, la matriz Jacobiana que relaciona las velocidades articulares con las velocidades de traslación y rotación del extremo del robot expresadas en el sistema de coordenadas de la base se puede obtener como una matriz de 6 $\times$ n	(n=número de grados de libertad) expresada por columnas como:

\begin{equation}
\textbf{J}=
  \begin{bmatrix}
   \textbf{J}_1 \vert&\textbf{J}_2 \vert&.....&\textbf{J}_n \\
\end{bmatrix}
\label{jmut}
\end{equation}

Donde 

\begin{equation}
J_i=
  \begin{cases}
    \begin{bmatrix}
    ^0z_{i-1}\times^{i-1}p_n\\
    ^0z_i-1
    \end{bmatrix}       & \quad \text{Si el eslabón } i \text{ es de rotación}\\
    
    \begin{bmatrix}
    ^0z_{i-1}\\
    0
    \end{bmatrix}       & \quad \text{Si el eslabón } i \text{ es de traslación}\\
  \end{cases}
  \label{jacobiana}
\end{equation}


\section{Desarrollo y Resultados}

\subsection{Método geométrico}

Para el caso del manipulador de 7 DOF analizado anteriormente se requiere lo siguiente para obtener la Jacobiana 

\begin{center}
$^0z_0=^0A_0(1:3,3)=(0,0,1)^T$\\
$^0z_1=^0A_1(1:3,3)$\\
$^0z_2=^0A_2(1:3,3)$\\
$^0z_3=^0A_3(1:3,3)$\\
$^0z_4=^0A_4(1:3,3)$\\
$^0z_5=^0A_5(1:3,3)$\\
$^0z_6=^0A_6(1:3,3)$\\
$^0z_7=^0A_7(1:3,3)$\\
\end{center}

y

\begin{center}
$^0\text{p}_7=^0A_7(1:3,4)-^0A_0(1:3,4)$\\
$^1\text{p}_7=^0A_7(1:3,4)-^0A_1(1:3,4)$\\
$^2\text{p}_7=^0A_7(1:3,4)-^0A_2(1:3,4)$\\
$^3\text{p}_7=^0A_7(1:3,4)-^0A_3(1:3,4)$\\
$^4\text{p}_7=^0A_7(1:3,4)-^0A_4(1:3,4)$\\
$^5\text{p}_7=^0A_7(1:3,4)-^0A_5(1:3,4)$\\
$^6\text{p}_7=^0A_7(1:3,4)-^0A_6(1:3,4)$\\

\end{center}

Para luego sustituir en (\ref{jacobiana}) y obtener (\ref{jmut}), donde los parámetros Denavit-Hartenberg son

\begin{table}[h!]
\centering
 \begin{tabular}{|c|c| c| c |c|} 
 \hline
 $i$& $\theta_i$ & $d_i$ & $\alpha_i$ & $a_i$ \\ [0.5ex] 
 \hline\hline
 1& $q_1$ & 0 & -90 & 0 \\ 
 2& $q_2$ & 0 & 90 & 0 \\
 3& $q_3$ & $3$ & -90 & 0 \\
 4& $q_4$ & 0& 90 & 0 \\
 5& $q_5$ & $5$& -90 & 0\\
 6& $q_6$ & 0 & 90 & 0\\
 7& $q_7$ & $7$ & 0 & 0 \\ [1ex] 
 \hline
 \end{tabular}
 \caption{Parámetrs Denavit-Hartenberg para el manipulador de la figura 1}
 \label{table:1}
\end{table}

Con MATLAB y el Robotics Toolbox de Peter Corke \cite{Corke17a} es posible obtener el modelo del brazo cuando el valor de los ángulos de las articulaciones son (2)

\begin{lstlisting}[language=Matlab,frame=single,basicstyle=\scriptsize,breaklines=true]
%Create SerialLink object with the Denavit-Hartenberg's parameters
robot=SerialLink([Revolute('alpha',-pi/2) Revolute('alpha',pi/2) Revolute('d',3,'alpha',-pi/2) Revolute('alpha',pi/2) Revolute('d',5,'alpha',-pi/2) Revolute('alpha', pi/2) Revolute('d',7)],'name','7DOF Robot');

%Set of joint angles in radians
q=[deg2rad(70),deg2rad(20),deg2rad(-30),deg2rad(60),deg2rad(-15),deg2rad(75),deg2rad(10)]; 
qd=[3;2;9;8;5;4;7]; %Angular velocity (rad/s)

%3D plot of the robot at the given joint angles
robot.plot(q,'deg','jointdiam',.2);
\end{lstlisting}

\begin{figure}[h]
\caption{Configuración del manipulador}
\centering
\includegraphics[width=1\textwidth]{robot_position.png}
\label{fig1}
\end{figure}

\newpage
El código se muestra a continuación y se puede acceder con el siguiente \href{https://github.com/Gerdid/Jacobian}{link}.

\lstinputlisting[language=Python,basicstyle=\scriptsize,breaklines=true,backgroundcolor = \color{anti-flashwhite},caption=Programa de Python para encontrar el espacio de trabajo de un manipulado de 7 DOF]{Jacobian-7DOF_Robot.py} 

Y los resultados obtenidos con el método geométrico son

\begin{center}
\begin{tabular}{c}
\begin{lstlisting}[language=Matlab,basicstyle=\scriptsize,breaklines=true]
---Spatial Velocity---
[[-113.38609027]
 [  61.74034154]
 [-122.30221837]
 [  -0.55582786]
 [  15.77468003]
 [   3.90278175]]
\end{lstlisting}
\end{tabular}
\end{center}

y la matriz Jacobiana obtenida es

\begin{lstlisting}[language=Matlab,basicstyle=\scriptsize,breaklines=true]
j0 =

   -4.3911   -0.5851   -4.6761   -2.7556   -3.7881   -3.9929         0
    8.0875   -1.6076    7.7999   -4.2814    4.8505   -4.8766         0
   -0.0000   -6.8924   -2.0856   -7.9455   -2.8002   -3.0456         0
    0.0000   -0.9397    0.1170   -0.6531    0.7064   -0.5602    0.6006
    0.0000    0.3420    0.3214    0.7377    0.6749    0.7174    0.0075
    1.0000         0    0.9397   -0.1710    0.2133   -0.4141   -0.7995

\end{lstlisting}


una matriz con dimensiones de 6 $\times 7$. Cada fila corresponde a un grado de libertad cartesiano. Cada columna corresponte a cada articulación, es la velocidad espacial en el efector final creada por la velocidad correspondiente en la articulación. En esta configuración, el movimiento de la articulación 1, la primera columna, causa movimiento en las direcciones $x$ y $y$ y rotación en el eje $z$, etcétera.

\subsection{Método analítico}
Para el manipulador de 7 DOF se necesita obtener la matriz de Denavit-Hartenberg para obtener los datos necesarios, lo cual se realizó mediante el programa de MATLAB a continuación.

\lstinputlisting[language=Matlab,basicstyle=\scriptsize,breaklines=true,backgroundcolor = \color{anti-flashwhite},caption=Programa de MATLAB para encontrar el espacio de trabajo de un manipulado de 7 DOF]{JacobianoAnalitico.m}

Los resultados son:
\begin{center}
\begin{tabular}{c}
\begin{lstlisting}[language=Matlab,basicstyle=\scriptsize,breaklines=true]
s =
  
   -113.4
    61.74
   -122.3
  -0.5965
    15.78
    3.426
 
\end{lstlisting}
\end{tabular}
\end{center}

Y la matriz jacobiana analítica es:
\begin{center}
\begin{tabular}{c}
\begin{lstlisting}[language=Matlab,basicstyle=\scriptsize,breaklines=true]
Ja =
	
   -4.39     -0.585     -4.68     -2.76     -3.79      -3.99     0
    8.09      -1.61       7.8     -4.28      4.85      -4.88     0
       0      -6.89     -2.09     -7.95      -2.8      -3.05     0
       0      -1.56     0.201     -1.07      1.19     -0.918     1
       0      0.354      0.32     0.746     0.666      0.724     0
       1      -1.24       1.1     -1.03      1.16      -1.15     0

\end{lstlisting}
\end{tabular}
\end{center}

\subsection{Comprobación con MATLAB}
Para comprobar los resultados obtenidos por los algoritmos desarrollados por nosotros se ejecutó el siguiente código en MATLAB haciendo uso de la funcion \texttt{jacob0()} que obtiene matriz Jacobiana que mapea la velocidad de las articulaciones con la velocidad del efector final.

El código probado es

\lstinputlisting[language=Matlab,basicstyle=\scriptsize,breaklines=true,backgroundcolor = \color{anti-flashwhite}]{Robot_Jacobian.m}

y los resultados obtenidos son

\begin{center}
\begin{tabular}{c}
\begin{lstlisting}[language=Matlab,basicstyle=\scriptsize,breaklines=true]
s =
 -113.3861
   61.7403
 -122.3022
   -0.5558
   15.7747
    3.9028
\end{lstlisting}
\end{tabular}
\end{center}

\section{Conclusiones}

\subsection{Didier de la Mora} 
La obtención de párametros es importante para la caracterización de un manipulador robótico, en esta actividad se estudió la matriz jacobiana con el método analítico y geométrico y se implementó un programa en Python que obtiene el vector de velocidades lineales y angulares del efector final. Estudio más detallado en la implementación del programa es necesario para asegurar su correcto funcionamiento.

\subsection{Teresa Peña}
Con esta actividad fue posible obtener el modelo cinemático de un brazo de 7 grados de libertad a partir de la obtención de las matrices Jacobianas geométrica y analítica, la cual relaciona la velocidad de las coordenadas articulares y la posición y oriencación del efector final. Para esto se analizaron los valores obtenidos en la matriz de transformación homogénea, los vectores directores comprendidos en ellos y la relación de las velocidades articulares con las lineales y angulares.

\section{Referencias}
\renewcommand{\bibname}{Referencias}
\bibliographystyle{ieeetr}
\bibliography{bib}
%Corke, P. (2017). Robotics, Vision and Control (2nd ed., Vol. 118). Springer International Publishing. doi:10.1007/978-3-319-54413-7

\vspace{1cm}

\section{Código de Honor}
Doy mi palabra de que he realizado esta actividad con integridad académica.

\end{document}