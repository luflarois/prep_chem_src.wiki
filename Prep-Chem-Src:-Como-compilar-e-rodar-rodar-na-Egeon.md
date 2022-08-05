### Módulos

A compilação deve ser feita com o compilador GNU. Carregue os módulos:

```bash
module purge
module load ohpc
```
### Compilação

Compile o código com as opções do Gfortran e química adequada (RELACS_TUV):

```bash
cd bin/build
make OPT=gfortran CHEM=RELACS_TUV clean
make OPT=gfortran CHEM=RELACS_TUV
```
### Rodada

Para rodar você deve exportar as bibliotecas NetCDF e HDF5:

```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/ohpc/pub/libs/gnu9/impi/netcdf/4.7.4/lib:/opt/ohpc/pub/libs/gnu9/impi/netcdf-fortran/4.5.3/lib/:/opt/ohpc/pub/libs/gnu9/impi/hdf5/1.10.8/lib
```
Vá para seu diretório de rodada e preencha corretamente o arquivo **prep_chem_sources.inp** com as informações e dados da rodada.

Rode o prep_chem:

```bash
/home/luiz.rodrigues/prep_chem_src/bin/prep_chem_sources_RELACS_TUV_.exe
```

As saídas serão escritas em no arquivo apontadoi por **chem_out_prefix**



***







