# Tugas Harian KAL2


**matriks**

$$
[A \mid I] = \left( \begin{array}{cccc|cccc}
1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 \\
2 & -1 & 1 & -1 & 0 & 1 & 0 & 0 \\
1 & 2 & -1 & 1 & 0 & 0 & 1 & 0 \\
3 & -1 & 2 & 1 & 0 & 0 & 0 & 1
\end{array} \right)
$$

**eliminasi baris**

Ubah bagian kiri jadi identitas $I$:

$$
\begin{aligned}
\text{Baris } 2 &\to \text{Baris } 2 - 2 \times \text{Baris } 1 \\
\text{Baris } 3 &\to \text{Baris } 3 - \text{Baris } 1 \\
\text{Baris } 4 &\to \text{Baris } 4 - 3 \times \text{Baris } 1
\end{aligned}
$$

Lanjutkan eliminasi sampai kiri jadi:

$$ [I \mid A^{-1}] $$

**Hasil akhir**

$$
A^{-1} = \begin{pmatrix}
-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} & 0 \\
\frac{3}{2} & -1 & -1 & \frac{1}{2} \\
1 & -1 & -\frac{1}{2} & \frac{1}{2} \\
-1 & 1 & 1 & -\frac{1}{2}
\end{pmatrix}
$$