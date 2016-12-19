> **NOTE**: VLAN refers to an NPU VLAN object which is modeled as a Linux bridge.

## Create VLAN using Python
**1**. Import the CPS and CPS object Python library.

    import cps_object
    import cps

**2**. Create a CPS object.

    cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

**3**. Define the VLAN ID.

    VLAN_ID=100
    cps_obj.add_attr("base-if-vlan/if/interfaces/interface/id",VLAN_ID)

**4**. Define the VLAN type with an L2 or L2 VLAN ID.

    cps_obj.add_attr('if/interfaces/interface/type','ianaift:l2vlan')

**5**. Associate a create operation with the CPS object to create a new VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'create'}

**6**. Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

**7**. Verify the return value.

    if not transaction:
       raise RuntimeError ("Error creating Vlan")

See [create_vlan.py](https://github.com/amybuck/opx-docs/wiki/create_vlan.py) to view the Python application example.