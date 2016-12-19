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