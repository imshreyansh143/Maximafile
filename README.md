Practical 1

v1: matrix([1,2,3]);
A: matrix([1+%i, 2], [3, 4-i%]);
transpose(A);
conjugate(transpose(A));


Practical -2

A: matrix([1,2,3], [0,1,4], [5,6,0]);
determinant(A);
invert(A);
adjoint_A: determinent(A)*invert(A);


Practical -3

A: matrix([1,2,-1,4], [2,4,3,5], [-1,-2,6,-7]);
triangularize(A);
rank(A);

Practical-4

load(linearalgebra);
eqns: [x+y+z=6, 2*x-y+3*z=14,x+2*y-z=2];
vars: [x,y,z];
linsolve(eqns,vars);

Practical -5

eqns: [2*x-y-z=0,x-2*y+3*z=0,3*x+5*y-2*z=0];
vars: [x,y,z];
linsolve(eqns,vars);


Practical -6

load(linearalgebra);
A: matrix([1,2,1],[2,4,2],[3,6,3]);
columnspace(A);
nullspace(A);


Practical -7

v1: [1,2,3]$
v2:[2,4,6]$
v3: [1,1,1]$
M: transpose(matrix(v1,v2,v3));
rank(M);
c1*v1 + c2*v2;

Practical -8

load(linearalgebra);
S: [matrix([1],[1],[0]), matrix([1],[0],[1]),marix([0],[1],[1])];
gramschmidt(S);

Practical -9

A:matrix([1,2],[3,4]);
eigenvalues(A);
eigenvectors(A);


Practical -10

E: matrix([1,2],[3,4]);
MessageMatrix: matrix([12,9],[14,5]);
Cipher : E . MessageMatrix;
Original : invert(E) . Cipher;



Practical -11

load(vect);
phi: x^2*y + y^2*z +z^2*x;
grad(phi);

Practical -12

load(vect);
V: x^2*y*i + y^2*z*j+z^2*x*k;
div(V);


Practical -13

load(vect);
V: x*y*i + y*z*j +z*x*k;
curl(V);











