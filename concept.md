# Calculating the score for a leaf concept

Given variables:
- $`C_l`$ the leaf concept of which the score is calculated.
- $`S`$ the students to be considered for the concept score.
- $`E`$ the exams to be considered for the concept score.

$`\texttt{value}(C_l,a)`$ the value a given answer $`a`$ has for concept $`C_l`$. $`A`$ is the set of all answers for all questions in the exams in $`E`$.

```math
	\texttt{MaxScore}(C_l, A) = \sum_{a \in A} \texttt{value}(C_l,a), \\
	\texttt{chosen}(s,a) = \begin{cases} 
							    1 & \text{if $s$ chose answer $a$} \\
						   		0 & \text{if $s$ did not choose answer $a$}
						   \end{cases}, \\
	\texttt{score}(C_l, S, A) = \sum_{s \in S}\sum_{a \in A} \texttt{chosen}(s,a) \cdot \texttt{value}(C_l,a), \\
	\texttt{Score}(C_l, S, A) = \frac{100 \cdot \texttt{score}(C_l, S, A)}{\left|S\right|\cdot\texttt{MaxScore}(C_l, A)}
```

# Calculating the score for a non-leaf concept

Given variables:
- $`C`$ the non-leaf concept of which the score is calculated.
- $`S`$ the students to consider for the concept score.
- $`E`$ the exams to be considered for the concept score.

$`A`$ is the set of all answers for all questions in the exams in $`E`$.

```math
	\texttt{Score}(C, S, A) = \frac{\sum_{c \in \texttt{children}(C)} \texttt{weight}(c,C) \cdot \texttt{Score}(c, S, A)}{\sum_{c \in \texttt{children}(C)}\texttt{weight}(c,C)}
```

Where $`\texttt{weight}(c,C)`$ is the weight of child concept $`c`$ of parent concept $`C`$.