# ARC Simulation with ASV map (ROS 2 + Gazebo Sim)

Target: **ROS 2 Jazzy + Gazebo Harmonic** 


Proyek ARC mengimplementasikan simulasi kendaraan otonom yang mampu mengikuti jalur yang telah ditentukan sebelumnya, mendeteksi objek berwarna menggunakan visi komputer, menghindari rintangan, dan menangkap objek target di lokasi yang telah ditentukan.

Proyek ini mengintegrasikan ROS 2 Jazzy, Gazebo Harmonic, Python, dan OpenCV untuk mendemonstrasikan navigasi otonom dan persepsi berbasis visi dalam lingkungan simulasi.

## 1. Project Overview
Proyek ARC adalah simulasi navigasi otonom yang dirancang untuk menyelesaikan tugas akhir semester.

Sistem ini terdiri dari kendaraan simulasi, kotak sasaran, dan sistem persepsi berbasis kamera.

Kendaraan tersebut menavigasi arena dengan menggunakan kombinasi algoritma pengikut jalur dan umpan balik visual. Robot mengikuti lintasan yang telah ditentukan sebelumnya, mendeteksi bola merah dan hijau, mempertahankan arah yang diperlukan saat melewati rintangan, serta mendekati kotaa-kotak yang telah ditentukan untuk melakukan operasi pengambilan gambar.

Simulasi ini menyediakan dua jalur navigasi yang saling bercermin:
- Lajur A: Jalur sisi kiri.
- Lajur B: Jalur sisi kanan, yang merupakan cerminan jalur dari A.

Kedua jalur tersebut menggunakan arsitektur navigasi dan persepsi yang sama.

## 2. Project Objectives
Tujuan utama proyek ini adalah:
- Mengembangkan sistem navigasi otonom menggunakan ROS 2.
- Mensimulasikan robot otonom di Gazebo Harmonic.
- Menerapkan pelacakan jalur menggunakan algoritma Pure Persuit.
- Mengembangkan deteksi objek berbasis kamera menggunakan OpenCV.
- Menerapkan penghindaran rintangan berdasarkan posisi objek dan aturan jalur.
- Menampilkan pergerakan robot, objek yang terdeteksi, dan informasi navigasi menggunakan RViz.

## 3. Features

## 3.1 Autonomous Navigation
Robot tersebut mengikuti lintasan garis tengah yang telah ditentukan sebelumnya dengan menggunakan algoritma Pure Persuit.

Pengendali menghitung arah kemudi yang diinginkan berdasarkan posisi kendaraan saat ini dan titik proyeksi di sepanjang lintasan.
  
## 3.2 Computer Vision
Deteksi objek diimplementasikan menggunakan OpenCV dan segmentasi warna HSV.
Sistem ini mendeteksi tiga warna objek:

| Warna | Objek |
|---|---|
| Merah | Bola Penghalang (Obstacle Ball) |
| Hijau | Bola Penghalang (Obstacle Ball) dan Kotak Target (Target Box) |
| Biru | Kotak Target (Target Box) |

Alur kerja deteksi meliputi:
- Konversi warna RGB ke HSV.
- Penetapan ambang batas HSV.
- Operasi pembukaan morfologis.
- Deteksi kontur.
- Ekstraksi kotak pembatas.
- Klasifikasi Objek.
- Perkiraan jarak dan arah.

## 3.3 Obstacle Avoidance
Pengendali navigasi menggunakan hasil deteksi kamera untuk mengidentifikasi bola rintangan berwarna merah dan hijau.
Robot menyesuaikan arah kemudinya sesuai dengan aturan yang berlaku untuk melewati rintangan.

Susunan rintangan berbeda antara Jalur A dan Jalur B (Mirroring).

## 3.4 Target Alignment and Image Capture
Di lokasi pengambilan gambar yang telah ditentukan, robot:
1. Berhenti mengikuti lintasan normal.
2. Masuk ke mode penyelarasan.
3. Mengidentifikasi kotak target menggunakan deteksi kamera.
4. Menyesuaikan arahnya menuju target.
5. Memulai proses pengambilan gambar.
6. Kembali ke lintasan navigasi.
7. Gambar yang diambil mencakup versi mentah dan versi yang telah diberi anotasi.

## 3.5 Visualization
RViz menampilakn visualisasi dari:
- Model robot dan sistem koordinat.
- Gambar kamera dan kotak pembatas deteksi .
- Penanda rintangan dan target yang terdeteksi .
- Batas arena dan jalur navigasi.
- Titik-titik lookahead.
- Status dan kemajuan navigasi.
- Lintasan robot.

## 4. System Architecture Block Diagram
Sistem ini terbagi menjadi beberapa modul fungsional yang saling berkomunikasi melalui topik ROS 2.
<img width="452" height="990" alt="image" src="https://github.com/user-attachments/assets/c3677595-65c4-4a87-8e16-e41b6d2c862b" />

Modul visualisasi tambahan menampilkan informasi arena, penanda robot, dan data navigasi ke RViz.

## Main System Components

| Component | Responsibility |
|---|---|
| Gazebo | Mensimulasikan robot, arena, tantangan, dan sensor |
| Vision Node | Memproses gambar kamera dan menerbitkan hasil deteksi objek |
| Vision Core | Melakukan deteksi objek dan estimasi jarak berbasis HSV |
| Navigator | Menghubungkan komunikasi ROS 2 dengan pengendali navigasi |
| Controller | Menerapkan pelacakan jalur, penghindaran rintangan, dan merekam status |
| Odom TF | Memproses odometri ground-truth dan menerbitkan pose robot serta TF |
| Field Visualization | Menerbitkan penanda arena dan lintasan ke RViz |

## 5. Technologies and Requirements

## Software

| Technology | Version |
|---|---|
| Ubuntu| 24.04 LTS|
| ROS 2| Jazzy |
| Gazebo| Harmonic |
| Python| Python 3 |
| OpenCV| Image processing and object detection|
| NumPy| Numerical operations |
| RViz2| Robot dan visualisasi lingkungan |
| Colcon| ROS 2 workspace build system |

## ROS 2 Dependencies
- rclpy
- std_msgs
- sensor_msgs
- geometry_msgs
- nav_msgs
- visualization_msgs
- tf2_ros_py
- ros_gz_sim
- ros_jz_bridge
- robot_state_publisher
- rviz2

Additional Python Dependencies:
- opencv-python atau Ubuntu's python3-opencv
- numpy

## 6. Project Sturcture

```bash
Project-ARC-1/
│
├── build
├── install
├── log
│
└── asv_ws/
    │
    ├── README.md
    │
    └── src/
        └── asv_sim/
            │
            ├── asv_sim/
            │   ├── controller.py
            │   ├── field.py
            │   ├── navigator.py
            │   ├── vision_node.py
            │   ├── vision_core.py
            │   ├── field_viz.py
            │   └── odom_tf.py
            │
            ├── config/
            │   └── bridge.yaml
            │
            ├── launch/
            │   └── sim.launch.py
            │
            ├── models/
            │   └── asv_car/
            │
            ├── urdf/
            │   └── asv_car.urdf
            │
            ├── worlds/
            │   └── arc_world.sdf
            │
            ├── rviz/
            │   └── asv.rviz
            │
            ├── tools/
            │   ├── make_world.py
            │   └── sim_check.py
            │
            ├── package.xml
            ├── setup.py
            └── setup.cfg
```
**Important File**

| File | Description |
|---|---|
| controller.py | Menerapkan algoritma Pure Persuit, penghindaran rintangan, penyelarasan target, dan transisi status navigasi |
| field.py | Menentukan dimensii arena, posisi rintangan, dan lintasan navigasi |
| navigator.py | Node ROS 2 yang bertanggung jawab atas kontrol navigasi dan komunikasi topik |
| vision_node.py | Menerima gambar kamera, memproses deteksi, dan menangani pengambilan gambar |
| vision_core.py | Menerapkan deteksi objek berbasis HSV dan anotasi gambar |
| field_viz.py | Menerbitkan penanda visualisasi arena dan jalur navigasi |
| odom_tf.py | Memproses odomteri ground-truth Gazebo serta mempublikasikan pose robot dan TF |
| bridge.yaml | Mengonfigurasi komunikasi antara Gazebo dan ROS 2 |
| sim.launch.py | Menjalankan simulasi beserta node-node ROS 2-nya |
| make_world.py | Membuat dunia Gazebo berdasarkan definisi arena |
| sim_check.py | Melakukan uji navigasi dan penglihatan secara offline (not yet) |

## 7. Installation Guide
## 7.1 Install Dependencies

Pastikan Ubuntu 24.04 dan ROS 2 Jazzy sudah terinstal.

Pasang paket ROS 2 yang diperlukan:

```bash
sudo apt update

sudo apt install \
ros-jazzy-ros-gz \
ros-jazzy-robot-state-publisher \
ros-jazzy-tf2-ros-py \
python3-opencv \
python3-numpy
```
## 7.2 Clone Repositori

```bash
git clone https://github.com/Acell-dot/Project-ARC-1.git
```

## 7.3 Navigasikan ke workspace
```bash
cd Project-ARC-1/asv_ws
```

## 7.4 Build the workspace
```bash
source /opt/ros/jazzy/setup.bash

colcon build --symlink-install
```

## 7.5 Source the workspace
```bash
source install/setup.bash
```

## 8. Cara menjalankannya
## 8.1 Launch Lane A
```bash
ros2 launch asv_sim sim.launch.py lane:=a
```
## 8.2 Launch Lane B
```bash
ros2 launch asv_sim sim.launch.py lane:=b
```
Lajur B menggunakan geometri arena yang cerminan dari Lajur A.

## 8.3 Launch tanpa navigasi autonomous
```bash
ros2 launch asv_sim sim.launch.py autonomous:=false
```
Dalam mode ini, robot muncul tanpa kendali navigasi otonom dan dapat menerima perintah kecepatan manual melalui /cmd_vel.

## 3 8.4 Generate the Gazebo World
Jika konfigurasi arenanya di modifikasi di field.py, regenerasi world-nya:
```bash
cd asv_ws/src/asv_sim

python3 tools/make_world.py
```
Setelah meregenerasi world-nya, rebuild workspace-nya.

## 9. Navigation and Control Implementation
## 9.1 Pure Persuit Algorithm
Pure persuit digunakan untuk menghitung perintah kemudi yang diperlukan agar dapat mengikuti lintasan garis tengah yang telah ditentukan sebelumnya.

Pengendali ini menggunakan:

**| Parameter | Value |**
|---|---|
| Kecepatan nominal | 0.55 m/s |
| Jarak pandang ke depan | 0,75 m |
| Batas kecepatan sudut | ±1,6 rad/s |

Pengendali menentukan titik pandang ke depan di sepanjang lintasan dan menghitung kesalahan arah antara robot dan titik target.
Perintah kemudi yang dihasilkan digunakan untuk mengarahkan kendaraan di sepanjang lintasan.

## 9.2 Visual Feedback
 Deteksi Kamera memberikan informasi tambahan untuk navigasi.

 Pengendali menggunakan posisi relatif bola merah dan bola hijau untuk:
 - Mengidentfikasi gerbang rintangan.
 - Memperkirakan pusat gerbang.
 - Memperbaiki arah robot.
 - Mempertahankan arah yang diperlukan saat melewati rintangan.

## 9.3 Navigation State Machine
Pengendali navigasi menerapkan empat status utama:
**| Status | Deskripsi |**
|---|---|
| FOLLOW | Mengikuti lintasan yang telah ditentukan sebelumnya dan melakukan penghindaran rintangan |
| ALIGN | Menghentikan robot dan menyelaraskan arahnya ke kotak target |
| SHOOT | Melakukan operasi pengambilan gambar dan menunggu sebelum melanjutkan |
| DONE | Menandakan bahwa putaran navigasi telah selesai |

Transisi status memungkinkan robot untuk melakukan navigasi dan pengambilan gambar target dalam satu misi otonom,

## 10. Computer Vision Implementation
Deteksi objek diimplementasikan di dalam vision_core.py.

Sistem menggunakan warna segmentasi HSV untuk mengidentifikasi objek dalam gambar kamera.

**Detection Progress**
```bash
Camera Image -> RGB COnversation -> Color Thresholding -> Morphological Opening -> Contour Detection
                                                                                           |
                                                                                           v
                            Detection Output <- Distance & Bearing Estimation <- Bounding Box Extraction
```
**Klasifikasi Objek**

Sistem ini membedakan antara bola dan kotak berdasarkan posisi gambar objek tersebut relatif terhadap cakrawala kamera yang diperkirakan.

Objek yang melampaui cakrawala diklasifikasikan sebagai bola.

Objek yang berwarna hijau dan biru terdeteksi di bawah cakrawala dapat diklasifikasikan sebagai kotak.

Hasil deteksi berisi informasi seperti:
- Warna objek.
- Jenis objek.
- Posisi relatif pada sumbu X dan Y.
- Jarak yang diperkirakan.
- Kotak pembatas.
- Status pemotongan deteksi.

## 11. ROS 2 Communication
Sistem menggunakan ROS 2 untuk pertukaran data sensor, perintah nagivasi, dan informasi visualisasi.

**Main Topics**
| Topic | Message Type | Description |
|---|---|---|
| `/camera/image_raw` | `sensor_msgs/Image` | Raw camera image from Gazebo. |
| `/vision/image_annotated` | `sensor_msgs/Image` | Camera image with detection annotations. |
| `/vision/detections` | `std_msgs/String` | JSON-formatted object detection results. |
| `/robot_pose` | `geometry_msgs/PoseStamped` | Robot pose in the map frame. |
| `/cmd_vel` | `geometry_msgs/Twist` | Vehicle velocity command. |
| `/nav/status` | `std_msgs/String` | Current navigation state and progress. |
| `/nav/markers` | `visualization_msgs/MarkerArray` | Navigation visualization markers. |
| `/vision/markers` | `visualization_msgs/MarkerArray` | Detected object markers. |
| `/capture/trigger` | `std_msgs/String` | Triggers target image capture. |
| `/capture/image` | `sensor_msgs/Image` | Captured annotated image. |
| `/capture/info` | `std_msgs/String` | Capture information in JSON format. |
| `/odom_gt` | `nav_msgs/Odometry` | Ground-truth odometry from Gazebo. |
| `/odom_map` | `nav_msgs/Odometry` | Odometry expressed in the map frame. |
| `/robot_path` | `nav_msgs/Path` | Recorded robot trajectory. |



