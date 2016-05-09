Bi2Se3 is a 3D strongly topological insulator.

## Construct Wannier function
Here we don't list the standard procedure to construct Wannier functions with Wannier90, please read [VASP wiki](http://cms.mpi.univie.ac.at/wiki/index.php/The_VASP_Manual) or user guide of [Wannier90](http://wannier.org).

In this example, we choose VASP to do the first principle calculation and construct Wannier functions. We only list the key input files. 

#### POSCAR
```
Bi2Se3
1.0
-2.069  -3.583614  0.000000
 2.069  -3.583614  0.000000
 0.000   2.389075  9.546667
Bi   Se
 2   3
Direct
 0.3990    0.3990    0.6970
 0.6010    0.6010    0.3030
 0     0     0.5
 0.2060    0.2060    0.1180
 0.7940    0.7940    0.8820
```

#### INCAR
```
SYSTEM = Bi2Se3
EDIFF = 1E-8
PREC = N
LSORBIT = .TRUE.
LORBIT = 11
ISMEAR =  0
SIGMA  =  0.05
GGA    = PE
ISYM = -1
ENCUT = 300.00 eV
MAGMOM = 3600*0.0
ISTART = 1
ICHARG = 11
NBANDS = 60
LWANNIER90 = .TRUE.
LWRITE_MMN_AMN = .TRUE.
```

#### wannier90.win
```
num_wann = 30
num_bands = 60
num_iter=0
dis_num_iter=1000
dis_win_min = -2.0
dis_win_max = 18.0
dis_froz_min = -2.0000
dis_froz_max = 5.5000
hr_plot =.true.

begin projections
Bi : px; py; pz
Se : px; py; pz
end projections

spinors = .true.
```

## Run wann_tools
When we get wannier90_hr.dat, then we can run wann_tools with the input.dat

#### input.dat
```
wannier90_hr.dat ! input file
output           ! output file's filename
T                ! BulkBand_calc
F                ! SlabBand_calc
F                ! WireBand_calc
T                ! SlabSS_calc
T                ! SlabArc_calc
F                ! SlabSpintexture_calc
T                ! wanniercenter_calc
F                ! berry
100              ! Nk
500              ! omega number
-0.60 0.50       ! omegamin omegamax
0                ! E_arc
10               ! nslab
1                ! np
18               ! NumOccupied
18               ! ntotch
2                ! soc
0.001            ! eta
4.4195           ! e-fermi
0.0              ! surf_onsite
0 0 0            ! Bx By Bz
-2.069  -3.583614  0.000000     ! crystal lattice information
 2.069  -3.583614  0.000000
 0.000   2.389075  9.546667
5                               ! number of atoms for projectors
Direct                          ! Direct or Cartisen coordinate
 Bi 0.3990    0.3990    0.6970
 Bi 0.6010    0.6010    0.3030
 Se 0     0     0.5
 Se 0.2060    0.2060    0.1180
 Se 0.7940    0.7940    0.8820
 3 3 3 3 3          ! number of projectors
Bi px py pz         ! projectors
Bi px py pz
Se px py pz
Se px py pz
Se px py pz
     4              ! number of k line only for bulk band
G 0.00000 0.00000 0.0000 Z 0.00000 0.00000 0.5000
Z 0.00000 0.00000 0.5000 F 0.50000 0.50000 0.0000
F 0.50000 0.50000 0.0000 G 0.00000 0.00000 0.0000
G 0.00000 0.00000 0.0000 L 0.50000 0.00000 0.0000  ! k point path
1 0 0    ! Umatrix for new lattice 001
0 1 0
0 0 1
2        ! numker of k line for 2D case
K 0.33 0.67 G 0.0 0.0  ! k path for 2D case
G 0.00 0.00 M 0.5 0.5
-0.1 -0.1      ! Original point for 2D k plane
 0.2  0.0      ! The first vector to define 2D k plane
 0.0  0.2      ! The second vector to define 2D k plane  for arc plots
0.00 0.00 0.00   ! Original point for 3D k plane
0.00 1.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```
### Results
* **Bulk band structure**

set 
```
T                ! BulkBand_calc
```
![](https://lh3.googleusercontent.com/-SsTgXPAXhrQ/Vy84JZ9rGPI/AAAAAAAAAQ4/t5MNVDKPmBYy9imrsn4iD4jML_bK3vLXQCCo/s640/Bi2Se3-bulkek.png)
* **Surface state spectrum A(k, E)**

set 
``` 
T                ! SlabSS_calc 
```
You can increase the number of k points and number of energies to get high resolution pictures. 
![](https://lh3.googleusercontent.com/-kvHxtSVLG34/Vy84K5xqzkI/AAAAAAAAARA/TuAme3SkenMwsjpgXsgH19K0GTOGMNPxACCo/s576/Bi2Se3-surfdos_l.png)
* **Surface state spectrum A(k, E=E0)**

set 
```
T                ! SlabArc_calc
```
![] (https://lh3.googleusercontent.com/-t4Fri2y7GQ4/Vy84J2FRSmI/AAAAAAAAAQ8/grWKwK_Dhbc-ngonyK-SWWd1JqUwbCYkgCCo/s576/Bi2Se3-arc_l.png)

* **Wannier charge center (WCC) at six k planes**

For Bi2Se3, it is a strong topological insulator. So the topological index should be 1,(000), which means the z2 number for k=0 plane should be 1, and for k=0.5 plane should be 0. 

please set this block to fix the plane you want to calculate the WCC
```
T                ! wanniercenter_calc
```
```
0.00 0.00 0.00   ! Original point for 3D k plane
0.00 1.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```

**k3= 0.0**
```
0.00 0.00 0.00   ! Original point for 3D k plane
1.00 0.00 0.00 ! The first vector to define 3d k space plane
0.00 0.50 0.00 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-VpuMcA_oRMY/Vy-vItloH3I/AAAAAAAAASI/KmpXFViP_iYRKDmzIKUSni7Z03DIgzT3ACCo/s576/Bi2Se3-wcc-k3-0.png)


**k3= 0.5**
```
0.00 0.00 0.50   ! Original point for 3D k plane
1.00 0.00 0.00 ! The first vector to define 3d k space plane
0.00 0.50 0.00 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-ZEHO7jcLLpo/Vy-vIIp4TuI/AAAAAAAAASI/8hCKQ_c1FvwtpZqsQTIlnqohFXlmSIFrwCCo/s576/Bi2Se3-wcc-k3-0.5.png)

**k2= 0.0**

```
0.00 0.00 0.00   ! Original point for 3D k plane
1.00 0.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-VRwciuY6TAQ/Vy-vH5zxJEI/AAAAAAAAASI/bx2ujPjQCP4JLHAPs9lNflw3k0xLnv47QCCo/s576/Bi2Se3-wcc-k2-0.png)

**k2= 0.5**

```
0.00 0.50 0.00   ! Original point for 3D k plane
1.00 0.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-SMmEqN0-MtA/Vy-vHRfbPhI/AAAAAAAAASI/QexXqQUWKj86CHPtke-bmrcMynjaicZTACCo/s576/Bi2Se3-wcc-k2-0.5.png)

**k1= 0.0**

```
0.00 0.00 0.00   ! Original point for 3D k plane
0.00 1.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-bR9qaIVziyI/Vy-vHS4TlWI/AAAAAAAAASI/KhNAEcv1CSUg_8UHtGZroGEM9azqtnUhACCo/s576/Bi2Se3-wcc-k1-0.png)

**k1= 0.5**

```
0.50 0.00 0.00   ! Original point for 3D k plane
0.00 1.00 0.00 ! The first vector to define 3d k space plane
0.00 0.00 0.50 ! The second vector to define 3d k space plane
```
![](https://lh3.googleusercontent.com/-9ZiPPSWi1yI/Vy-vHcXnAtI/AAAAAAAAASI/18vWBv05Ag0QPfh7lPqVL_Qk8qjPtFcYQCCo/s576/Bi2Se3-wcc-k1-0.5.png)