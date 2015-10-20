Welcome to the pt_XSF wiki!
This wiki serves to document the pt_XSF code downloadable from this 
GitHub repository.

pt_XSF is a toolkit for the computation of correlation functions to 1-loop in perturbation
theory in the Chirally rotated Schroedinger Functional (XSF). The XSF is described in [this article](http://arxiv.org/abs/1008.4857). Explicit expressions for the Feynman rules and for the diagrams 
contributing to the correlation functions included in the code can be found in [Pol Vilaseca's PhD thesis](https://github.com/PolVilaseca/Thesis/archive/master.zip) and in the notes found in the main directory of the current repository.

For any question or comments please email me to pol.vilaseca.mainar@gmail.com. 

# Directory structure

The files and directory structure contained in the project directory is the following:

    * Directories:

        ./pt_XSF/
        ./pt_XSF/bin :  Directory with the executables and object files. 
                        If not existing, it is created during compilation.
        ./pt_XSF/output : Directory to store the output of a run. If not 
                          existing, it is created during compilation.
        ./pt_XSF/source : Contains the makefile and the source files for the modules.
 

    * Files:
 
        ./pt_XSF/compile.sh : Bash script to control compilation
        ./pt_XSF/in.dat.src : Source input file
        ./pt_XSF/pt_runner.sh : Bash script to control running 
        ./pt_XSF/README.md : Readme file
        ./pt_XSF/sizelist : File with a list of lattice sizes L/a 

 
# Code structure

The code is structured in different modules. Every module is contained in a file of 
the same name of the module (in lower case letters) with the extension .f90. 
The modules fall within the following categories.

    * Control

        - Main: 
           Main program. Contains the external flow of the program. It
	  calls sequentially a set of routines to read input files, set up the 
	  details of the execution, and finally calls Compute_stuff,
	  which controls the computation.

        - Compute: 
	   Module containing a control subroutine "Compute_stuff" that gets information 
	  about what to compute and calls the subroutines which compute
	  the requested observables. The set of subroutines "compute_X", where X is a specific 
          observable, are subsequently called to calculate the set of diagrams contributing
          to a specific observable. Finally, a set of instructions prints results on screen
	

    * Parameters and utilites

        - Input:
           All input parameters are declared and read in this module. These include parameters
          of the gauge and fermion actions, the choices of observables to compute, and 
          some options for the run which will be described in section "Running" in this wiki. 
          The module also contains a subroutine to print in screen the relevant input parameters.
   
        - GammaMatrices:
           This module contains the definitions of the gamma matrices and of all the 
          objects constructed as combinations of gamma matrices. Some functions
          are defined for multiplying a given 4x4 matrix with spinor indices by 
          some particular combinations of gamma matrices.

        - Parameters:
           This module contains the definitions of some parameters in the rest of the computation,
          i.e. the number pi or the imaginary number i, or group theoretical factors in the 
          fundamental representation of SU(3). Moreover, the module also collects a set of functions
          useful in different parts of the calculation (traces of products of 4x4 matrices,
          functions for naming correlation functions, ...).


    * Feynman rules

        - Vertices:
           Module containing subroutines for calculating the different vertices appearing
          at 1-loop order in fermionic correlation functions.

        - Propagators:
           Module containing functions to compute the fermion and gluon propagators. 
          Gluon propagators are included for the Wilson action and for the Luescher-Weisz
          action. For the fermions, only the XSF is included. 

    * Observables

        - TreeLevel_gX:
           Module containing the function to compute the gX correlation at tree-level.

        - TreeLevel_g1:
           Module containing the function to compute the g1 correlation at tree-level.

        - TreeLevel_gVt:
           Module containing the function to compute the gVt correlation at tree-level.

        - TreeLevel_lY:
           Module containing the function to compute the lY correlation at tree-level.

        - TreeLevel_l1:
           Module containing the function to compute the l1 correlation at tree-level.

        - TreeLevel_lVt:
           Module containing the function to compute the lVt correlation at tree-level.

        - TreeLevel_4f_G1:
           Module containing the function to compute the 4f_G1 correlation at tree-level.

        - TreeLevel_4f_G2:
           Module containing the function to compute the 4f_G2 correlation at tree-level.

        - TreeLevel_4f_Gk1:
           Module containing the function to compute the 4f_Gk1 correlation at tree-level.

        - TreeLevel_4f_Gk2:
           Module containing the function to compute the 4f_Gk2 correlation at tree-level.

        - OneLoop_gX:
           Module containing the functions to compute the diagrams contributing to 
         the correlation gX at 2-loop.

        - OneLoop_g1:
           Module containing the functions to compute the diagrams contributing to 
         the correlation g1 at 2-loop.

        - OneLoop_gVt:
           Module containing the functions to compute the diagrams contributing to 
         the correlation gVt at 2-loop.

        - OneLoop_lY:
           Module containing the functions to compute the diagrams contributing to 
         the correlation lY at 2-loop.

        - OneLoop_l1:
           Module containing the functions to compute the diagrams contributing to 
         the correlation l1 at 2-loop.

        - OneLoop_lVt:
           Module containing the functions to compute the diagrams contributing to 
         the correlation lVt at 2-loop.

        - OneLoop_4f_G1:
           Module containing the functions to compute the diagrams contributing to 
         the correlation 4f_G1 at 2-loop.

        - OneLoop_4f_G2:
           Module containing the functions to compute the diagrams contributing to 
         the correlation 4f_G2 at 2-loop.

        - OneLoop_4f_Gk1:
           Module containing the functions to compute the diagrams contributing to 
         the correlation 4f_Gk1 at 2-loop.

        - OneLoop_4f_Gk2:
           Module containing the functions to compute the diagrams contributing to 
         the correlation 4f_Gk2 at 2-loop.

# Compiling
  
  The code is prepared to be compiled using the intel fortran compiler ifort. For using
other compilers, the function loop_limits in the Parameters module will need to be modified.
The code and performance has only been tested for the ifort compiler. At this stage of development
it is strongly recomended to stick to this compiler.

    * Requisits:
        - intel fortran compiler ifort (tested for v11.0 or later).
        - Lapack library.
        - Blas library.
        - OpenMP.


   For compiling, simply run the "compile.sh" script from the main directory. The script creates the 
"./pt_XSF/bin" and "./pt_XSF/output" directories (if they do not exist), compiles and links all the modules in "./pt_XSF/source" and moves the executables to "./pt_XSF/bin". Make sure to specify the source
path for the ifort compiler. Moreover, you might need to edit the makefile to specify paths for the lapack and blas libraries.
  
   For cleaning, type make clean in "./pt_XSF/source/".


# Running

For running the code you need to edit the files "./pt_XSF/pt_runner.sh", "./pt_XSF/input.dat.src"
and "./pt_XSF/sizelist".

    * ./pt_XSF/pt_runner.sh : 

        This file calls the the main executable for running. 
        You'll need to specify

        - OMP_NUM_THREADS : the number of threads for the omp process.
        - OMP_STACKSIZE : the stacksize for the omp job.

        For choosing the lattice sizes, you can either specify to loop over the range of L/a 
        specified in the script, or in the range of L/a contained in the file "./pt_XSF/sizelist".
        To choose, just comment or uncomment one of the following lines

         #for size in `cat sizelist`
         for size in {6..48..2}

 


        If you want the results to be printed on screen rather than in a file, 
        uncomment the line
                           time ./pt_simple.out
        and comment the lines 
                           time ./pt_simple.out > ./output.dat
                           mv ./output.dat ../output/$size.dat


    * ./pt_XSF/sizelist :
          This file contains a list of lattice spaces L/a for which the correlation 
         functions are be computed. The file contains a single column, where every row
         is a single integer number.


    * ./pt_XSF/input.dat.src :
           This file is the input file of the main code and contains all the parameters
         of the fermion and gauge actions, instructions on what to compute, and the 
         choices of observables. Let's have a look at each parameter.

        - Setup parameters:
        
          * l_size : Size of the lattice L/a. Assigned directly from "./pt_XSF/sizelist"
          *  m0: fermion bare mass
          * csw: tree-level cSW coefficient
          * ds: tree-level boundary counterterm ds
          * zf: tree-level boundary counterterm zf
          * theta: theta angle for the fermionic spatial boundary conditions.
          * mom_deg: Take advantage of degeneracy of momentum in the 
                     different spatial directions? 1 = yes, 0 = no
          * G_act: choice of gauge action. 1 = Pl, 2 = LW
          * lambda: gauge fixing parameter
          * diag_g : Take advantage of a diagonal gauge ? 
                     1 = yes, 0 = no
          * deriv : Compute observables at x0 or also at x0+1 and x0-1
                    (in order to calculate finite diferences)??
                    1 = compute x0-1, x0 and x0+1
                    0 = compute x0
          * rm0zf_f : Read m0 and zf from a file?
                      1 = yes, 0 = no.
                      If yes, the file containing m0 and zf should be located in 
                      the "./pt_XSF/bin/" directory. 

        - What to compute: Here we specify which observables have to be computed.
                           An observable marked with 1 will be computed. Those 
                           marked with 0 will not be computed. The possible
                           observables to compute at this stage are the following.

          * gX
          * lY
          * g1
          * l1
          * gVt
          * lVt
          * G1_4f
          * G2_4f
          * Gk1_4f
          * Gk2_4f

        - Which objects: Here we specify which contributions to the observables
                         specified before are going to be computed. 
                         1 = to be computed,  0 = not to be computed.
                         The possible contributions to compute are the following.

          * tree : tree level contribution
          * 1loop : 1-loop contribution
          * counter : counterterm contribution


        - Which cases: Here we specify the combinations of flavours
                       and gamma structure to be computed.

          * f1: flavour 1, 1 = u, 2 = d.
          * f2: flavour 2, 1 = u, 2 = d.
          * f3: flavour 3, 1 = u, 2 = d (only for 4 fermion operators).
          * f4: flavour 4, 1 = u, 2 = d (only for 4 fermion operators).
          * g_i: gamma matrix choice for the fermion bilinears.
                 If computing gX: 
                   1 = A0, 2 = P, 3 = V0, 4 =S
                 If computing lY: 
                   1 = Ak, 2 = Vk, 3 = Tk0, 4 =Ttk0
          * g_i2: gamma matrix choice for a second fermion bilinears. 
                  (RESIDUAL PARAMETER FROM A PREVIOUS VERSION. SHOULD
                   BE ELIMINATED).
          * 4f_pair: Integer number indexing a particular combination of gamma
                     structures for the 4-fermion operators. The number is in the 
                     range 4f_pair in [1,16], for the 16 possible combinations of gamma 
                     matrix structures. The possible combinations we have are:
                     1: SP 
                     2: PS 
                     3: V0A0 
                     4: V1A1
                     5: V2A2
                     6: V3A3
                     7: A0V0
                     8: A1V1
                     9: A2V2
                    10: A3V3
                    11: T01Tt01
                    12: T02Tt02 
                    13: T03Tt03
                    14: T12Tt12
                    15: T13Tt13
                    16: T23Tt23
          * kdir: integer number in the interval [1,3] which specifies which of the 3
                  spatial directions to compute if considering the Gk1_4f or the Gk2_4f 
                  correlation functions.

After specifying the previous files, to run the code, from the "./pt_XSF/" directory
one simply runs:

pt_runner.sh


                 
                  



# Output
  After each run, a file is generated for every value of L/a considered and stored in the "./pt_XSF/output/" directory (unless otherwise specified in the input file). Each output file is named after the size L/a considered. For example, if one does a calculation for L/a in [4,6,8], then the following files will be generated in "./pt_XSF/output/": "4.dat", "6.dat", "8.dat".

  The contents of the output file should be self-explanatory. The first lines contain a list with the parameters of the calculation. Following this list there is a table with 4 columns. The first column contains the name of the correlation function and the diagram being computed. The first row contains the tree-level diagram. The last for rows contain the sum of all 1-loop diagrams followed by the contribution of the counterterms, respectivelly. The second column contains the value of x_0 at which the correlations are evaluated. The third and fourth columns contain the values of the real and imaginary parts of the correlation functions, respectivelly. For illustration, lets consider an example:

    
    *lat_size=           6                  
    *m0=  0.000000000000000E+000
    *csw=   1.00000000000000     
    *ds=  0.500000000000000     
    *zf=   1.00000000000000     
    *theta=  0.000000000000000E+000
    *G_action=           1
    *lambda_gf=   1.00000000000000     
 
    *gPud_0:           3   3.00000000000000       0.000000000000000E+000
    *gPud_1a:           3 -0.358497801794557       0.000000000000000E+000
    *gPud_1a:           3 -0.358497801794557       0.000000000000000E+000
    *gPud_2:           3  1.972533245090278E-002 -5.702292568222140E-023
    *gPud_3a:           3  1.668227919483670E-002  1.606553620516275E-018
    *gPud_3b:           3  1.668227919483670E-002 -1.657015786579462E-018
    *gPud_4a:           3  3.825815762196939E-002 -9.561874019489998E-022
    *gPud_4b:           3  3.825815762196939E-002  1.452857178732438E-021
    *gPud_5a:           3 -0.133162110478905       3.262797847157493E-018
    *gPud_5b:           3 -0.133162110478905      -3.024094579145256E-018
    *gPud_6a:           3 -0.908702695617134       0.000000000000000E+000
    *gPud_6b:           3 -0.908702695617134       0.000000000000000E+000
    *gPud_7:           3  0.865531121589484      -6.174021376279632E-019
    *gPud_1loop:           3  -1.80558788810719      -4.287213888278120E-019
    *gPud_dm:           3  -6.00000000000000       0.000000000000000E+000
    *gPud_zf:           3  0.000000000000000E+000  0.000000000000000E+000
    *gPud_ds:           3  0.000000000000000E+000  0.000000000000000E+000

    
    do i =1,2
    enddo

# Contact

You can contact me at pol.vilaseca.mainar@gmail.com