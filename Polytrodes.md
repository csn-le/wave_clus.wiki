## How-To
Wave_clus is also able to do spike sorting from polytrodes (including tetrodes), concatenating the spikes from different channels and taking them as a single shape for clustering purposes. 

First, write the name of the files you want to process as polytrode in a text file named as _polytrode1.txt_.
> For example if your polytrode1 is channels 21 to 25, _polytrode1.txt_ will contain:
> ```
> my_channel_21.mat
> my_channel_22.mat
> my_channel_23.mat
> my_channel_24.mat
> my_channel_25.mat
> ```

Second, do the spike detection by typing in the Matlab command window the batch file `Get_spikes_pol(1)` which will produce the output file _polytrode1_spikes.mat_ containing the spike times and shapes. Then execute `Do_clustering(1)` which produces the file _times_polytrode1.mat_.

Third, you can visualize and change the clustering results with GUI by loading _times_polytrode1.mat_. Using the _Plot_polytrodes_ button you will be able to visualize the clusters in each channel. The _Plot all projections_ gives the peak amplitudes of the spikes for each channel against the others

In case you may want to process another polytrode at the same time, you just have to make the file _polytrode2.txt_, type `Get_spikes_pol(1:2)` and `Do_clustering(1:2)`. Same for any number of polytrodes.

