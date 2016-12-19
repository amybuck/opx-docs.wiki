## Configure IP address using Python

**1**. Import the CPS object Python library.

    import cps_utils

**2**. Define the `ifindex` and prefix length of the interface to set the IP address.

    ifindex=16 ip_addr="10.0.0.1"
    pfix_len=16
    ip_attributes = {"base-ip/ipv4/ifindex": ifindex,"ip":ip_addr,"prefix-length":pfix_len}

**3**. Define the attribute type to convert the IP address between string and byte-array format.

    cps_utils.add_attr_type('base-ip/ipv4/address/ip',"ipv4")
    cps_obj=cps_utils.CPSObject('base-ip/ipv4/address',data=ip_attributes)

**4**. Create the CPS transaction.

    cps_update = ('create', cps_obj.get())

**5**. Add the CPS operation and object pair to a new transaction.

    transaction = cps_utils.CPSTransaction([cps_update])

**6**. Verify the return value.

    ret = transaction.commit()
    if not ret:
      raise RuntimeError ("Error configuring IP Address")

See [configure_ip_address.py](https://github.com/amybuck/opx-docs/wiki/configure_ip_address.py) to view the Python application example.