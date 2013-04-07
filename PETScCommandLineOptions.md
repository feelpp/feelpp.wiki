#summary Some command line options for PETSc
#labels Featured
#sidebar TableOfContents

= Introduction =

You can provide PETSc options on the command line (e.g. `feel_doc_laplacian -ksp_type cg`)
and in a file
 * either as default options in a .petscrc file in your home directory
 * in an cfg file, specified to getdp with the --config-file option (e.g. `feel_doc_laplacian --config-file=opts.cfg )


Here are some useful PETSc options:

== To use GMRES+ILU(3) with a relative tolerance of 1e-12 and a restart of 300: ==
{{{
-ksp_rtol 1.e-12
-ksp_type gmres
-ksp_gmres_restart 300
-pc_type ilu
-pc_factor_levels 3
}}}
== To use PETSc's direct LU solver==
{{{
-ksp_type preonly
-pc_type lu
}}}
== To use the direct LU solver from UMFPACK ==
{{{
-ksp_type preonly
-pc_type lu
-pc_factor_mat_solver_package umfpack
}}}

==To use the direct LU solver from MUMPS==

{{{
-ksp_type preonly
-pc_type lu
-pc_factor_mat_solver_package mumps
}}}

== To preallocate 300 nonzero elements per line in the matrix ==
{{{
-petsc_prealloc 300
}}}

== To monitor the linear solver residuals ==
{{{
-ksp_monitor
}}}

== To monitor the non-linear solver residuals ==
{{{
-snes_monitor
}}}

== To monitor the slepc eigen value solver residuals ==
{{{
-eps_monitor
}}}

== To use GMRES+Jacobi with a relative tolerance of 1e-12 and a restart of 100: ==
{{{
-ksp_rtol 1.e-12
-ksp_type gmres
-ksp_gmres_restart 100
-pc_type jacobi
-pc_factor_levels 3
}}}