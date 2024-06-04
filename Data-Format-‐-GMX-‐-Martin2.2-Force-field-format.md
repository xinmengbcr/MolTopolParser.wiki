- [ source ] martini_v2.2.itp
- [ note ] extracted for illustration

```text
[ defaults ]
1 1

[ atomtypes ]
; STANDARD types, 4:1 mapping
; polar type
P5 72.0 0.000 A 0.0 0.0
P4 72.0 0.000 A 0.0 0.0
P3 72.0 0.000 A 0.0 0.0
P2 72.0 0.000 A 0.0 0.0
P1 72.0 0.000 A 0.0 0.0
; intermediate polar
Nda 72.0 0.000 A 0.0 0.0

SQa 45.0 0.000 A 0.0 0.0
SQ0 45.0 0.000 A 0.0 0.0

; AMINO ACIDS (required for Q-C interactions inside proteins)
AC2 72.0 0.000 A 0.0 0.0
AC1 72.0 0.000 A 0.0 0.0

; BIG particle type (to prevent freezing of water)
BP4 72.0 0.000 A 0.0 0.0

[ nonbond_params ]
; i j   funda c6 c12
; self terms
  P5    P5      1       0.24145E-00     0.26027E-02 ; supra attractive
  SP5   SP5     1       0.10620E-00     0.67132E-03 ; 75supra attractive, s=0.43
  P4    P4      1       0.21558E-00     0.23238E-02 ; attractive
  BP4   BP4     1       0.21558E-00     0.23238E-02 ; attractive
  SP4   SP4     1       0.94820E-01     0.59939E-03 ; 75attractive, s=0.43

;;;;;; WATER (representing 4 H2O molecules)

[ moleculetype ]
; molname       nrexcl
  W             1

[ atoms ]
;id     type    resnr   residu  atom    cgnr    charge
 1      P4      1       W       W       1       0

```