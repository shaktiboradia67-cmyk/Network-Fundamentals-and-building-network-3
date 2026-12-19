# Network-Fundamentals-and-building-network-3
# Q1.<p>Assign your laptop a static IPv4 address on your own phone hotspot. Connect to the hotspot, read the mask and gateway from `ipconfig`, then in an Administrator terminal set a free address from the same subnet with `netsh interface ip set address` and prove it with a `ping` to the hotspot gateway. Save the commands and output in 'static_ip_proof.txt'. Hint: Syntax is `netsh interface ip set address name="Wi-Fi" static <ip> <mask> <gateway>`; find the adapter name with `netsh interface show interface`. Constraint: Change settings only on the hotspot connection, never on a home router or shared Wi-Fi.</p>
Ans.> # 🌐 Task: Configure Static IPv4 Address on Mobile Hotspot

## 🎯 Objective
To configure a static IPv4 address on the laptop connected to a personal mobile hotspot and verify network connectivity by pinging the hotspot gateway.

## 🛠️ Procedure

### 🔹 Step 1: Connect to Your Mobile Hotspot
1. Turn on your personal mobile hotspot.
2. Connect your laptop to the hotspot using Wi-Fi.
3. Open Command Prompt as Administrator.

### 🔹 Step 2: Find Network Configuration

Execute:

```cmd
ipconfig
```

Note the following details:
- IPv4 Address
- Subnet Mask
- Default Gateway

### 🔹 Step 3: Find the Wi-Fi Interface Name

Execute:

```cmd
netsh interface show interface
```

Identify the active Wi-Fi interface name.

### 🔹 Step 4: Assign a Static IPv4 Address

Use the following command syntax:

```cmd
netsh interface ip set address name="Wi-Fi" static <STATIC_IP> <SUBNET_MASK> <GATEWAY_IP>
```

Replace the placeholders with:
- `STATIC_IP`: A free IP address in your hotspot subnet.
- `SUBNET_MASK`: The subnet mask obtained from `ipconfig`.
- `GATEWAY_IP`: The hotspot gateway address.

**Example only:**

```cmd
netsh interface ip set address name="Wi-Fi" static 192.168.43.100 255.255.255.0 192.168.43.1
```

Do not use this example unless these values match your hotspot network and the IP address is confirmed free.

### 🔹 Step 5: Verify Static IP Configuration

Execute:

```cmd
ipconfig
```

Confirm that the IPv4 address matches the static IP you assigned.

### 🔹 Step 6: Test Network Connectivity

Ping the hotspot gateway:

```cmd
ping -n 4 <GATEWAY_IP>
```

Successful replies indicate connectivity to the hotspot gateway.

### 🔹 Step 7: Save Proof Output

Open Notepad and save the following information in:

```text
static_ip_proof.txt
```

## 📄 Static IP Configuration Proof

**1. Network Interface Name:**
```text
Wi-Fi
```

**2. Initial Network Configuration:**
```text
[Paste the relevant ipconfig output here]
```

**3. Interface Information:**
```cmd
netsh interface show interface
```

**4. Static IP Configuration Command:**
```cmd
netsh interface ip set address name="Wi-Fi" static <STATIC_IP> <SUBNET_MASK> <GATEWAY_IP>
```

**5. Updated Network Configuration:**
```text
[Paste the updated ipconfig output here]
```

**6. Gateway Ping Command:**
```cmd
ping -n 4 <GATEWAY_IP>
```

**7. Ping Output:**
```text
[Paste the actual ping output here]
```

## 📊 Expected Results

- ✅ Laptop connected to personal mobile hotspot.
- ✅ Static IPv4 address successfully configured.
- ✅ Subnet mask and gateway correctly assigned.
- ✅ Updated IPv4 configuration verified.
- ✅ Successful ping replies from the hotspot gateway.

## 🏁 Conclusion

Successfully configured a static IPv4 address on the laptop connected to a personal mobile hotspot. Verified the network configuration using `ipconfig` and tested connectivity by pinging the hotspot gateway. Documented all commands and outputs in `static_ip_proof.txt`.

## 📂 Submission File

`static_ip_proof.txt`

**⚠️ Important:** Perform this configuration only on your own mobile hotspot connection. Ensure the selected IP address is unused and does not conflict with the hotspot's DHCP assignments. Restore automatic IP configuration after completing the experiment if required.
# Q2.<p>Work out your hotspot subnet's CIDR prefix, network address, broadcast address, first and last usable hosts and usable host count from the mask you saw. Prove the calculation by setting your laptop to the highest usable host address that is not the gateway and pinging the gateway from it. Add the calculation and ping result to 'static_ip_proof.txt'. Hint: Usable hosts = 2^(host bits) - 2. Constraint: Calculate by hand; use a calculator only to check.</p>
Ans.> # 🌐 Task: IPv4 Subnetting and Static IP Configuration

## 🎯 Objective
To calculate the hotspot network's CIDR prefix, network address, broadcast address, usable host range, and usable host count. Configure the laptop with the highest usable host IP address (excluding the gateway) and verify connectivity by pinging the hotspot gateway.

## 🛠️ Procedure

### 🔹 Step 1: Identify Network Configuration

Open Command Prompt and execute:

```cmd
ipconfig
```

Note the following details:
- IPv4 Address
- Subnet Mask
- Default Gateway

### 🔹 Step 2: Calculate Subnet Information

Perform the subnet calculation manually using the subnet mask.

**Subnet Calculations:**

- CIDR Prefix: [Enter calculated prefix]
- Network Address: [Enter network address]
- Broadcast Address: [Enter broadcast address]
- First Usable Host: [Enter first usable IP]
- Last Usable Host: [Enter last usable IP]
- Default Gateway: [Enter gateway IP]

**Usable Host Formula:**

Usable Hosts = 2^(Host Bits) - 2

**Calculation:**

- Total Bits in IPv4 Address = 32
- Host Bits = 32 - CIDR Prefix
- Usable Hosts = 2^(Host Bits) - 2

### 🔹 Step 3: Identify the Highest Usable Host

Select the highest usable IP address that is different from the default gateway.

```text
Highest Usable Host = [Enter selected IP address]
```

Ensure that this address is not assigned to another device or reserved by the hotspot DHCP server.

### 🔹 Step 4: Configure the Static IP Address

Open Command Prompt as Administrator.

Find the interface name:

```cmd
netsh interface show interface
```

Configure the highest usable host address:

```cmd
netsh interface ip set address name="Wi-Fi" static <HIGHEST_USABLE_IP> <SUBNET_MASK> <GATEWAY_IP>
```

Replace the placeholders with your calculated values.

### 🔹 Step 5: Verify IP Configuration

Execute:

```cmd
ipconfig
```

Confirm that the laptop has been assigned the selected static IPv4 address.

### 🔹 Step 6: Test Gateway Connectivity

Execute:

```cmd
ping -n 4 <GATEWAY_IP>
```

Verify that the gateway responds successfully.

## 📊 Expected Results

- ✅ CIDR prefix calculated.
- ✅ Network address identified.
- ✅ Broadcast address identified.
- ✅ First and last usable host addresses calculated.
- ✅ Usable host count calculated.
- ✅ Highest usable host configured as static IP.
- ✅ Successful ping to the hotspot gateway.

## 📄 Proof File: static_ip_proof.txt

Add the following information to your existing `static_ip_proof.txt` file:

### 1. Original Network Configuration

```text
IPv4 Address: [Actual IPv4 address]
Subnet Mask: [Actual subnet mask]
Default Gateway: [Actual gateway]
```

### 2. Manual
# Q3.<p>Add the IPv6 address 2001:db8:3::<a number from 10 to 99>/64 to the same adapter with `netsh interface ipv6 add address`, then show it in `ipconfig` beside your `fe80::` link-local address and make `ping -6` to your new address succeed. Append the output to 'static_ip_proof.txt'. Constraint: Do not expect internet access over this address, because 2001:db8::/32 is reserved for documentation.</p>
Ans.> # 🌐 Task: Configure Static IPv6 Address on Network Adapter

## 🎯 Objective
To configure a static IPv6 address on the same Wi-Fi adapter using the `netsh` command, verify the address using `ipconfig`, and test IPv6 connectivity using `ping -6`.

## 🛠️ Procedure

### 🔹 Step 1: Identify the Network Adapter

Open Command Prompt as Administrator and execute:

```cmd
netsh interface show interface
```

Identify the active Wi-Fi adapter.

### 🔹 Step 2: Add a Static IPv6 Address

Use an IPv6 address in the range `2001:db8:3::10` to `2001:db8:3::99`.

Example IPv6 address:

```text
2001:db8:3::25/64
```

Execute:

```cmd
netsh interface ipv6 add address interface="Wi-Fi" address=2001:db8:3::25/64
```

**Note:** Replace `Wi-Fi` with your actual adapter name and `25` with your chosen number between 10 and 99.

### 🔹 Step 3: Verify IPv6 Configuration

Execute:

```cmd
ipconfig
```

Check that the Wi-Fi adapter displays:

- Link-local IPv6 Address (`fe80::`)
- Manually configured IPv6 Address (`2001:db8:3::25`)
- IPv4 Address
- Subnet Mask
- Default Gateway

### 🔹 Step 4: Test IPv6 Connectivity

Execute:

```cmd
ping -6 2001:db8:3::25
```

The ping should successfully return replies from your newly configured IPv6 address.

### 🔹 Step 5: Save the Proof Output

Open the existing `static_ip_proof.txt` file and append the following information.

---

# 📄 IPv6 CONFIGURATION PROOF

## 1. Network Adapter Information

```cmd
netsh interface show interface
```

## 2. IPv6 Configuration Command

```cmd
netsh interface ipv6 add address interface="Wi-Fi" address=2001:db8:3::25/64
```

## 3. IPv6 Address Verification

```cmd
ipconfig
```

**Expected Address Information:**

```text
Link-local IPv6 Address: fe80::[actual link-local address]
IPv6 Address: 2001:db8:3::25
Prefix Length: 64
```

## 4. IPv6 Ping Test

**Command:**

```cmd
ping -6 2001:db8:3::25
```

**Output:**

```text
[Paste actual ping output here]
```

## 📊 Expected Results

- ✅ IPv6 address successfully added.
- ✅ `/64` prefix configured.
- ✅ Link-local IPv6 address remains visible.
- ✅ Static IPv6 address appears in `ipconfig`.
- ✅ IPv6 ping to the newly configured address succeeds.

## 🏁 Conclusion

Successfully configured a static IPv6 address on the Wi-Fi network adapter using the `netsh` command. Verified the IPv6 configuration using `ipconfig` and tested local IPv6 connectivity using `ping -6`.

## 📂 Submission File

`static_ip_proof.txt`

---

**📌 Important Note:** The IPv6 prefix `2001:db8::/32` is reserved for documentation and examples. It is not intended for public internet communication. A successful ping to your own configured address verifies local address functionality, not external IPv6 connectivity.
# Q4.<p>Finish by returning the adapter to DHCP with `netsh interface ip set address name="Wi-Fi" dhcp` and removing your IPv6 address with `netsh interface ipv6 delete address`. Confirm with `ipconfig` that a DHCP address is back and that `ping` to the gateway works, append the output to 'static_ip_proof.txt' and submit the file. Hint: The delete syntax is `netsh interface ipv6 delete address "Wi-Fi" <address>`.</p>
Ans.> # 🌐 Task: Restore DHCP Configuration and Remove Static IPv6 Address

## 🎯 Objective
To restore the Wi-Fi adapter to automatic DHCP configuration, remove the manually assigned IPv6 address, verify the network configuration using `ipconfig`, and test connectivity to the default gateway.

## 🛠️ Procedure

### 🔹 Step 1: Open Administrator Command Prompt

Open Command Prompt as Administrator.

Identify the Wi-Fi adapter:

```cmd
netsh interface show interface
```

### 🔹 Step 2: Restore IPv4 DHCP Configuration

Execute:

```cmd
netsh interface ip set address name="Wi-Fi" dhcp
```

This restores automatic IPv4 address assignment through DHCP.

### 🔹 Step 3: Remove the Static IPv6 Address

Execute the following command, replacing the example address with the IPv6 address configured earlier:

```cmd
netsh interface ipv6 delete address "Wi-Fi" 2001:db8:3::25
```

### 🔹 Step 4: Verify Network Configuration

Execute:

```cmd
ipconfig
```

Verify that:
- IPv4 address is assigned automatically.
- Subnet mask is displayed.
- Default gateway is available.
- The manually configured `2001:db8:3::25` address is removed.
- The link-local `fe80::` address remains available.

### 🔹 Step 5: Test Gateway Connectivity

Execute:

```cmd
ping -n 4 <GATEWAY_IP>
```

Replace `<GATEWAY_IP>` with your actual hotspot gateway address.

Verify that the gateway responds successfully.

---

# 📄 DHCP RESTORATION PROOF

## 1. Restore DHCP

```cmd
netsh interface ip set address name="Wi-Fi" dhcp
```

## 2. Remove Static IPv6 Address

```cmd
netsh interface ipv6 delete address "Wi-Fi" 2001:db8:3::25
```

## 3. Verify Updated Configuration

```cmd
ipconfig
```

**Actual Output:**

```text
[Paste the actual ipconfig output here]
```

## 4. Verify Gateway Connectivity

**Command:**

```cmd
ping -n 4 <GATEWAY_IP>
```

**Actual Output:**

```text
[Paste the actual ping output here]
```

## 📊 Expected Results

- ✅ IPv4 configuration restored to DHCP.
- ✅ Automatic IP address successfully obtained.
- ✅ Static IPv6 address removed.
- ✅ Link-local IPv6 address remains available.
- ✅ Default gateway is accessible.
- ✅ Ping to the gateway succeeds.

## 🏁 Conclusion

Successfully restored the Wi-Fi adapter to DHCP configuration and removed the manually assigned IPv6 address using Netsh commands. Verified the updated network configuration using `ipconfig` and confirmed network connectivity by pinging the default gateway.

## 📂 Submission File

`static_ip_proof.txt`

**Status:** Network configuration restoration completed after the static IPv4 and IPv6 addressing experiments.
