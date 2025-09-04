# KVM Ubuntu Cloud Init Setup

Repo ini menyediakan konfigurasi **cloud-init** (`user-data` dan `meta-data`) untuk membuat VM berbasis **Ubuntu Cloud Image** menggunakan **KVM**.

---

## 📦 Prasyarat

Pastikan sudah terinstall paket berikut di host:

```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst cloud-utils genisoimage whois -y
```

Cek apakah KVM berjalan:
```bash
kvm-ok
```

## 📥 Download Ubuntu 24.04 Cloud Image

Unduh image Ubuntu sesuai arsitektur host Anda:

### Untuk amd64
```bash
sudo wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

### Untuk arm64
```bash
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-arm64.img
```

## ⚙️ Konfigurasi Cloud Init
### File `meta-data`
```json
{
  "instance-id": "my-instance",
  "hostname": "my-vps"
}
```

### File `user-data`
```json
#cloud-config
hostname: my-vps
ssh_pwauth: true

users:
  - name: myuser
    sudo: ALL=(ALL) NOPASSWD:ALL
    lock_passwd: false
    passwd: <password_hash>
```

### 🔑 Buat password hash dengan:
```bash
mkpasswd --method=SHA-512 your_password_here
```

## 💾 Membuat Disk VM

Buat disk baru (contoh 20GB):
```bash
sudo qemu-img create -f qcow2 -b noble-server-cloudimg-amd64.img -F qcow2 disk-vps.qcow2 20G
```

Pastikan `disk-vps.qcow2`, `user-data`, dan `meta-data` ada di root folder repo.

## 📀 Membuat ISO Cloud Init

Buat ISO berisi konfigurasi:
```bash
sudo cloud-localds cloud-init.iso user-data meta-data
```

## 🖥️ Instalasi VM

Contoh instalasi VM dengan 4 CPU, RAM 4GB, dan bridge `br0`:

```bash
sudo virt-install \
  --name my-vps \
  --memory 4096 \
  --vcpus 4 \
  --disk path=/home/kvm-vms/my-vps/disk-vps.qcow2,format=qcow2 \
  --disk path=/home/kvm-vms/my-vps/cloud-init.iso,device=cdrom \
  --os-variant ubuntu24.04 \
  --import \
  --network bridge=br0 \
  --graphics none
```

### ⚠️ Perhatian:
Pastikan path disk (`--disk path=...`) mengarah ke folder VM Anda masing-masing.
Contoh: jika VM Anda bernama `vps-1`, buat folder `/home/kvm-vms/vps-1/` lalu simpan `disk-vps.qcow2` dan `cloud-init.iso` di sana.

## 🔌 Konfigurasi Jaringan
**Opsi 1: Bridge (Direkomendasikan)**

VM akan mendapat IP langsung dari router/ISP.

Edit netplan host:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eno1:
      dhcp4: no
  bridges:
    br0:
      interfaces: [eno1]
      dhcp4: yes
```

Terapkan perubahan:
```bash
sudo netplan apply
```

**Opsi 2: NAT (Default)**

Jika tidak mau konfigurasi bridge, bisa pakai NAT bawaan libvirt:
```bash
--network network=default
```

## ✅ Verifikasi

Cek status VM:
```bash
virsh list --all
```

Masuk ke console VM:
```bash
virsh console my-vps
```

Atau login via SSH dengan IP yang didapat dari bridge/NAT.

## 📚 References

- [Ubuntu Cloud Images](https://cloud-images.ubuntu.com/)
- [Cloud-Init Documentation](https://cloudinit.readthedocs.io/)
- [Libvirt Documentation](https://libvirt.org/documentation.html)
- [QEMU Documentation](https://www.qemu.org/documentation/)
- [Netplan Configuration](https://netplan.io/examples)
