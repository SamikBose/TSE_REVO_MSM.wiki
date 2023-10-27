Welcome to the TSE_REVO_MSM wiki!

(1) Start with the MSM_code: 

The output of the this code is the **transition probability matrix** of the Markov state models and subsequent **CSNs** (networks). We estimate properties such as** committor probabilities** and **MFPTs** from the CSNs (stored as output) . The properties (**ligand RMSD, minimum distance, weights, free energy etc**) of the clusters along with the **cluster-labels** from the MSM are also stored as output.  The input of this code are the_ h5 outputs of the WEPY simulation_. Also, the number of _cluster and lag time_ (currently set to 1, until we code up the REVO-MSM longer lag-time project) are some of the user define inputs. The prerequisite softwares are mentioned in README.

If you are running it as a DicksonLab member to try/enhance the codes (@fatemeh), I would strongly suggest not to change the paths pointing towards the h5 files. The first and foremost enhancement is making it modular i.e., using functions instead of a large code as it stands. Also, another pointer to look into is to use remove the usage of wepy_h5.get_trace_fields in the property calculation section and replace it with a faster function. 


(2) Reshape the cluster-labels: 

