# Running Examples

Once you've built the example folder, you should see an executable in the folder called something like `Main_ProcaKerrBH3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex`, assuming there were no compiler errors. 

You will need to set up the [parameter file](ParameterFiles.md) before executing the executable. Once your file is all setup, you can execute the simulation by running
```
./Main_ProcaKerrBH3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex params.txt
```

If you want to execute an MPI job (you probably do), then execute
```
mpirun -n 4 ./Main_ProcaKerrBH3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex params.txt
```
which will split the simulation across 4 MPI processes, parallelizing the evaluation of the boxes. 

### A note on OpenMP
GRBoondi (as it's dependent on GRChombo) has the ability to parallelize the internal evaluation of boxes, i.e. parallelize the cells that compose each box, using OpenMP. Its therefore important to tell the executable how many threads it is allowed to parallelize these loops. You can do this by export the following environment variable: `OMP_NUM_THREADS=N`. N is the number of threads/cores you alot to the internal execution of the boxes. If you dont export this environment variable, the executable will default to only 1 thread. 

Fortunatly, when you execute the simulation, information on the number of threads and number of MPI processes will be immediately printed to stdout, which will look something like:

```
number_procs = 1
 threads = 1
 mpi provided thread support = single
 simd width (doubles) = 8
```

The `number_procs` tells you how many MPI processes are being used and `threads` is how many OpenMP threads are used. If you dont specify `OMP_NUM_THREADS`, you will see `threads=1` and no OpenMP parallelization will be used, i.e. the internal loops for boxes will be serial. If you export `OMP_NUM_THREADS=8` for example, you will see `threads=8` and OpenMP will parallelize the loops over 8 threads, providing a massive speedup


### Batch jobs

More often than not, you will want to execute the simulation on a huge high performance computing cluster. You will need to know a lot about the specific cluster you have access to, such as the type of processor, the number of available cores, the number of available nodes, the memory limits, the time limits, etc. Then you need to create a batch script that setups the simulation for you, then submit the job into a queue using your clusters scheduler. 

For example, the cluster used in running the simulations in the published paper for GRBoondi was the Baden-Wuerttemberg HPC. The most powerful queue is the multiple_il queue, which allowes for the use of 5120 cpu cores across 80 compute nodes. The cluster uses the Slurm scheduler, so we need to create a slurm batch script in order to execute the simulations on the multiple_il queue. Here is a typical slurm batch script:

<slurmscript>

<summary> Example Slurm Script </summary>

```
#!/bin/bash

#SBATCH --job-name=GRBoondi_ProcaKerrBH


## redirect output
#SBATCH --output="GRMilijun/SlurmOut/%x_%j.out"
#SBATCH --error="GRMilijun/SlurmOut/%x_%j.err"

## send email on updates
#SBATCH --mail-type=BEGIN,END,FAIL,REQUEUE
#SBATCH --mail-user=<your email>

#############################################
## COMMENTED: set when calling sbatch
## An example command:  sbatch -J GRChombo_Proca -p multiple_il --mem=100gb -N 20 -t 48:00:00 --ntasks-per-node=8 --cpus-per-task=8 ~/JobScripts/GRChombo/ProcaSuperradiance/generic.slurm params_Dynamic_HighRes_AH.txt        
## -p is the queue
## -J is the job name
## -N is the number of compute nodes
## -t is the walltime limit
#############################################

###SBATCH --partition=multiple_il
###SBATCH --time=2-0
#### 12 nodes * 80 cores = ~1000 cores
###SBATCH --nodes=12
###SBATCH --ntasks-per-node=40
#### number of cpus per rank. Equals OMP threads per MPI rank
###SBATCH --cpus-per-task=2
#### memory per cpu
###SBATCH --mem-per-cpu=1950mb

export environment="testing"  ## values should be either 'prod' for production or 'testing' for testing

restartQ=false

# parse arguments
#first argument is positional and is the parameter file
# second argument is optional and is a flag telling if the simulation is from a restart file or not.
# if from a restart file, a new directory is not created and the original output_path is used
while [ $OPTIND -le "$#" ]
do
    if getopts r option
    then
        case $option
        in
            r) restartQ=true;;
        esac
    else
                ## PARAMETER FILE as 1st argument to the script, JUST NAME
        PARAMFILE=("${!OPTIND}")
        ((OPTIND++))
    fi
done


# CD to directory with executable and params folder
cd "/home/hd/hd_hd/hd_pb293/Documents/Github/GRMilijun/Examples/ProcaKerrBH"

module load vis/ffmpeg/5.1 numlib/gsl/2.6-intel-19.1 compiler/intel/2021.4.0 lib/hdf5/1.12.2-intel-2021.4.0-impi-2021.4.0 mpi/impi/2021.4.0

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export MPIRUN_OPTIONS="--bind-to core --map-by socket:PE=${OMP_NUM_THREADS}"
export NUM_CORES=${SLURM_NTASKS}*${OMP_NUM_THREADS}
## as suggested by Baden-Wurttemburg Cluster support ticket
export OMPI_MCA_btl_openib_if_exclude=mlx5_2



# some magic here: replace the output path with a dynamically generated one with the job id, only if not from a restart
if [ $restartQ = 'false' ]; then
        OUTPATH="/pfs/work7/workspace/scratch/hd_pb293-WS_GRChombo/${environment}/${SLURM_JOB_NAME}_${SLURM_JOB_ID}"
        mkdir $OUTPATH
        # replace the output_path line in params.txt
        sed -i 's|.*output_path.*|output_path = '"\"$OUTPATH\""'|' $PARAMFILE
else 
        # sed command from: https://stackoverflow.com/a/16675318/14667624
        OUTPATH=$(cat $PARAMFILE | grep "output_path" | sed 's/[^"]*"\([^"]*\).*/\1/')
fi





##### GRBoondi stuff now
#make data dir incase SmallDataIO fails
mkdir $OUTPATH/data

# cp parameters file to the output dir
cp $PARAMFILE $OUTPATH/params.txt

export EXECUTABLE="./Main_ProcaKerrBH3d_ch.Linux.64.mpiicpc.ifort.OPTHIGH.MPI.OPENMPCC.ex ${PARAMFILE}"

echo ""
echo ""
echo ""
echo "[ job ID = ${SLURM_JOB_ID} ]"
echo "[ running on $SLURM_PARTITION on nodes: $SLURM_NODELIST ]"
echo "[ with ${NUM_CORES} cores for ${SLURM_NTASKS} MPI tasks and ${OMP_NUM_THREADS} OMP threads each ]"
echo "[ now: $(date) ]"
echo ""
echo ""
echo "Parameter file:"
for line in "$(cat ${PARAMFILE})"
do
        echo "$line";
done
echo ""
echo ""
echo ""

startexe="mpirun -n ${SLURM_NTASKS} ${MPIRUN_OPTIONS} ${EXECUTABLE}"

echo $startexe
exec $startexe
echo "simulation finished"
exit 0
```

</slurmscript>

When you queue the simulation, you wait for it to start. You can monitor its progress by going to the pout directory in the output_path and watching the pout.* files. Each MPI rank will have its own pout file, so you can monitor each MPI rank individually. The overall progress of the simulation will be in the master rank, which prints to pout.0


## Expected Required Computing Resources

Since GRChombo exhibits both strong and weak scaling, GRBoondi inherits these properties as well. As an estimate of the amount of resources required to run a typical simulation, we perform a single simulation on four compute nodes of the Baden-Wuerttemberg HPC, with each compute node containing two Intel Xeon Platinum 8358 processors and 86GB of system RAM. 8 MPI processes are spawned on each node and 8 cores are allocated to each process. This processor supports AVX-512 and hence the SIMD width is 8. To give the program sufficient time to settle down into a steady state, we extract the simulation rate at $$t=50M$$. Using the `Examples/ProcaKerrBH` simulation as a proxy for the performance of GRBoondi, we set `L=64`, `N=64`, `dt_multiplier=0.2`, `hi_boundary = 1 1 1`, `lo_boundary = 1 1 2`, `max_box_size = min_box_size = 16`, a fixed AMR grid with 4 levels of refinement, and no extraction, integration, plot files, nor checkpoint files. With this configuration, we find a simulation rate of $$R_{t=50M} = 909 \frac{M}{hr}$$. Leveraging the weak and strong scaling, you can estimate your expected simulation rates using the above metrics.