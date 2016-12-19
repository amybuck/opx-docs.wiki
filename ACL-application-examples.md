> **NOTE**: Refer to the dell-base-acl.yang model which defines an ACL object and attributes before you configure ACL settings.

## Configure ACL using Python

**1**. Import the CPS object Python library.

    import cps_utils

**2**. Define the enum map.
>  **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3**. Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
     'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
     'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
      cps_utils.cps_attr_types_map.add_type(key, val)

See [configure_acl.py](https://github.com/amybuck/opx-docs/wiki/configure_acl.py) to view the Python application example.

## Create ACL table using Python
An ACL table groups entries and allows a packet to match one of the entries in the group. A packet can simultaneously match ACL entries in different tables. The table priority determines the order in which match criteria are applied.

**1**. Import the CPS object Python library.

    import cps_utils

**2**. Define the enum map.
> **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3**. Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
     'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
     'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
      cps_utils.cps_attr_types_map.add_type(key, val)

**4**. Create the CPS object and populate the attributes.

    cps_obj = cps_utils.CPSObject(module='base-acl/table')

**5**. Set the stage and priority.

    cps_obj.add_attr ('stage', e_stg['INGRESS'])
    cps_obj.add_attr ('priority', 99)

The allowed-match-list attribute is a YANG leaf list, which takes multiple values provided with a Python list.

    cps_obj.add_list ('allowed-match-fields', [e_ftype['SRC_MAC'], e_ftype['DST_IP'], e_ftype['DSCP'], e_ftype['IN_PORT']])

**6**. Define the CPS object.

    cps_update = ('create', cps_obj.get())

**7**. Define an add operation and object pair to the CPS transaction.
> **NOTE**: Each CPS transaction can hold multiple CPS operation and object pairs.

    cps_trans = cps_utils.CPSTransaction([cps_update])

**8**. Verify the return value.

    r = cps_trans.commit()
    if not r:
      raise RuntimeError ("Error creating ACL Table")

**9**. Retrieve the table ID from the ACL table - this ID is used for all operations in the ACL table.

    cps_get_val = cps_utils.CPSObject (module='base-acl/table', obj=r[0]['change'])
    tbl_id = cps_get_val.get_attr_data ('id')
    print "Successfully created ACL Table " + str(tbl_id)

See [create_acl.py](https://github.com/amybuck/opx-docs/wiki/create_acl.py) to view the Python application example.

#### Verify ACL table creation using CPS get

    # cps_get_oid.py 'base-acl/table'

    Key: 1.25.1638504.1638499.
    base-acl/table/npu-id-list = 0 base-acl/table/stage = 1
    base-acl/table/priority = 99
    base-acl/table/allowed-match-fields = 3,6,9,21 base-acl/table/id = 2

## Create ACL entry using Python
An ACL entry is a rule that consists of a set of filters that define packets to be matched, and a set of actions to be performed on the matched packets.


