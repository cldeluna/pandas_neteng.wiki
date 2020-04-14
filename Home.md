# Welcome to the pandas_neteng wiki!

## Overview of simple_mac_compare.py script

For this script you only need the pandas module installed.  I've taken some shortcuts to illustrate the comparison aspect of this.  In production scripts like this one, I use various other Python modules (TextFSM, requests, nornir, netmiko, and others) but I wanted to focus on the comparison aspects here with a minimal virtual environment (Python and Pandas).

`pip install pandas`

The script today works on static data but its set up to easily replace the static data functions with real time data gathering.
* From the legacy environment the output of the *show mac address-table* command form an NX-OS device
* From ACI the REST JSON response to GET https://{{URL}}/api/node/class/fvCEp.json

This static data is loaded and then manipulated to extract vlan and MAC (the NX-OS parsing grabs a few more values).  The data is manipulated to form a list of lists for each entry in the mac table.  In this data structure it is easy to iterate through the items and apply logic (is this nx-os mac in the aci mac list, etc.) however it is also very easy to make a Pandas data frame from this data structure.

Once we have data frames from each set of data, we add to each data frame a new column of normalized MACs so we can do comparisons.  The normalize_mac function takes in a MAC address in any format and strips out any punctuation, returning just the numbers and letters in lower case.


```
def normalize_mac(mac):
    """
    Given a Mac, strip periods, colons, or dashes form string and return result in lower case
    :param mac:
    :return:
    """
    return re.sub(r'(\.|:|\-)', '', mac).lower()
```

Now each data frame has a column titled 'normalized_mac' with MACs in the same format.  

```
NXOS Data Frame: 
    0    1               2        3 normalized_mac
0   *   98  0008.e3ff.fd8c  dynamic   0008e3fffd8c
1   *   98  0050.5684.5b01  dynamic   005056845b01
2   *   99  0000.0000.0100  dynamic   000000000100
3   *  750  a025.b5f2.5000  dynamic   a025b5f25000
4   *  750  a025.b5f2.5004  dynamic   a025b5f25004
5   *  704  0008.e3ff.fd8c  dynamic   0008e3fffd8c
6   *  700  0050.5680.5f61  dynamic   005056805f61
7   *  700  0050.5680.6564  dynamic   005056806564
8   *  700  0050.5684.5f2f  dynamic   005056845f2f
9   *  700  0050.5684.cca7  dynamic   00505684cca7
10  *  700  0050.5684.d66e  dynamic   00505684d66e
11  *  700  80e0.1d37.1e18  dynamic   80e01d371e18
12  *  700  80e0.1d37.1e1e  dynamic   80e01d371e1e
13  +  700  80e0.1d37.2b7c  dynamic   80e01d372b7c
14  *  700  80e0.1d37.2b82  dynamic   80e01d372b82
15  +  700  e4aa.5dac.81f6  dynamic   e4aa5dac81f6
16  *  700  e4aa.5dac.81f7  dynamic   e4aa5dac81f7
17  *  699  0008.e3ff.fd8c  dynamic   0008e3fffd8c
18  *  699  02a0.98d3.71f5  dynamic   02a098d371f5

ACI Data Frame: 
                   0         1 normalized_mac
0  42:5D:BC:C4:00:00  vlan-123   425dbcc40000
1  42:5D:BC:C4:00:00  vlan-121   425dbcc40000
2  42:5D:BC:C4:00:00  vlan-125   425dbcc40000
3  42:5D:BC:C4:00:00  vlan-127   425dbcc40000
4  00:50:56:80:65:64  vlan-700   005056806564
```

This approach lets us leverage the Pandas merge method so that we can easily merge the two data frames and determine what the difference are.

The merged data frame below shows the combined data frame along with where the data came from in the "Exist" column.  Now it is very easy to tell which Macs originated in the NXOS data and which are in ACI and which are in both!  This can be done in one command!

`    df_merged = pd.merge(df, df_aci, on='normalized_mac', how='outer', indicator='Exist')`

We build a new data frame called "df_merged".  The first argument is the "left" data frame (df) with the NX-OS data and the second argument (df_aci) is the "right" data frame with the ACI data.  We are merging on the 'normalized_mac' column and essentially doing an outer join for those familiar with databases using the 'normalized_mac' column as keys.  As if this was not good enough, the "indicator" parameter will add a column to the new resulting data frame telling us where the data came from (and if data was found in both data sets).

```
NX-OS and ACI MERGED Data Frame: 
    0_x  1_x               2        3 normalized_mac                0_y       1_y       Exist
0     *   98  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
1     *  704  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
2     *  699  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
3     *   98  0050.5684.5b01  dynamic   005056845b01                NaN       NaN   left_only
4     *   99  0000.0000.0100  dynamic   000000000100                NaN       NaN   left_only
5     *  750  a025.b5f2.5000  dynamic   a025b5f25000                NaN       NaN   left_only
6     *  750  a025.b5f2.5004  dynamic   a025b5f25004                NaN       NaN   left_only
7     *  700  0050.5680.5f61  dynamic   005056805f61                NaN       NaN   left_only
8     *  700  0050.5680.6564  dynamic   005056806564  00:50:56:80:65:64  vlan-700        both
9     *  700  0050.5684.5f2f  dynamic   005056845f2f                NaN       NaN   left_only
10    *  700  0050.5684.cca7  dynamic   00505684cca7                NaN       NaN   left_only
11    *  700  0050.5684.d66e  dynamic   00505684d66e                NaN       NaN   left_only
12    *  700  80e0.1d37.1e18  dynamic   80e01d371e18                NaN       NaN   left_only
13    *  700  80e0.1d37.1e1e  dynamic   80e01d371e1e                NaN       NaN   left_only
14    +  700  80e0.1d37.2b7c  dynamic   80e01d372b7c                NaN       NaN   left_only
15    *  700  80e0.1d37.2b82  dynamic   80e01d372b82                NaN       NaN   left_only
16    +  700  e4aa.5dac.81f6  dynamic   e4aa5dac81f6                NaN       NaN   left_only
17    *  700  e4aa.5dac.81f7  dynamic   e4aa5dac81f7                NaN       NaN   left_only
18    *  699  02a0.98d3.71f5  dynamic   02a098d371f5                NaN       NaN   left_only
19  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-123  right_only
20  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-121  right_only
21  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-125  right_only
22  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-127  right_only
```

Its very easy to query the data frame now:

```
Found 1 MAC(s): 
  0_x  1_x               2        3 normalized_mac                0_y       1_y Exist
8   *  700  0050.5680.6564  dynamic   005056806564  00:50:56:80:65:64  vlan-700  both


22 MAC(s) MISSING: 
    0_x  1_x               2        3 normalized_mac                0_y       1_y       Exist
0     *   98  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
1     *  704  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
2     *  699  0008.e3ff.fd8c  dynamic   0008e3fffd8c                NaN       NaN   left_only
3     *   98  0050.5684.5b01  dynamic   005056845b01                NaN       NaN   left_only
4     *   99  0000.0000.0100  dynamic   000000000100                NaN       NaN   left_only
5     *  750  a025.b5f2.5000  dynamic   a025b5f25000                NaN       NaN   left_only
6     *  750  a025.b5f2.5004  dynamic   a025b5f25004                NaN       NaN   left_only
7     *  700  0050.5680.5f61  dynamic   005056805f61                NaN       NaN   left_only
9     *  700  0050.5684.5f2f  dynamic   005056845f2f                NaN       NaN   left_only
10    *  700  0050.5684.cca7  dynamic   00505684cca7                NaN       NaN   left_only
11    *  700  0050.5684.d66e  dynamic   00505684d66e                NaN       NaN   left_only
12    *  700  80e0.1d37.1e18  dynamic   80e01d371e18                NaN       NaN   left_only
13    *  700  80e0.1d37.1e1e  dynamic   80e01d371e1e                NaN       NaN   left_only
14    +  700  80e0.1d37.2b7c  dynamic   80e01d372b7c                NaN       NaN   left_only
15    *  700  80e0.1d37.2b82  dynamic   80e01d372b82                NaN       NaN   left_only
16    +  700  e4aa.5dac.81f6  dynamic   e4aa5dac81f6                NaN       NaN   left_only
17    *  700  e4aa.5dac.81f7  dynamic   e4aa5dac81f7                NaN       NaN   left_only
18    *  699  02a0.98d3.71f5  dynamic   02a098d371f5                NaN       NaN   left_only
19  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-123  right_only
20  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-121  right_only
21  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-125  right_only
22  NaN  NaN             NaN      NaN   425dbcc40000  42:5D:BC:C4:00:00  vlan-127  right_only


============== SUMMARY ============== 
Of 23 Total MACs both legacy and ACI: 
        - FOUND         1 
        - MISSING       22 

```
