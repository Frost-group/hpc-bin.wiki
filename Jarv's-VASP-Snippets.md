* Graph ionic convergence from VASP
 * `grep "free  energy" OUTCAR   | awk '{print $5}' | feedgnuplot --terminal 'dumb 120,40' --exit`
* Graph electronic convergence from VASP (diff number of spaces...)
 * `grep "free energy" OUTCAR   | awk '{print $5}' | feedgnuplot --terminal 'dumb 120,40' --exit`
* Check POTCAR order with POSCAR (human verification)
 * ` grep TITEL POTCAR && head -n 8 POSCAR `