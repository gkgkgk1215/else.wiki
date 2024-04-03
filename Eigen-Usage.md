
# Conversion

* From std::array to Eigen::Matrix
```bash
Eigen::Map<Eigen::Matrix<double, 4, 4, Eigen::RowMajor>> T(T_init.data());
Eigen::Matrix4d T = Eigen::Map<Eigen::Matrix<double,4,4,Eigen::RowMajor>>(T_init.data());
Eigen::Matrix4d T(Eigen::Matrix<double,4,4,Eigen::RowMajor>::Map(T_init.data()));
Eigen::Affine3d T(Eigen::Matrix4d::Map(T_init.data()));
```

* From Eigen::Affine3d to Pose::Stamped
```bash
position_des = T.translation();
orientation_des = T.rotation();
```

* From Pose::Stamped to Eigen::Matrix
```bash
Eigen::Matrix4d T_des;
T_des.setIdentity();
T_des.block<3,3>(0,0) = Eigen::Matrix3d(orientation_des);
T_des.block<3,1>(0,3) = Eigen::Vector3d(position_des);
```

# IO Format
* Printing transform
```bash
Eigen::IOFormat CleanFmt(4, 0, ", ", "\n", "[", "]");
std::string sep = "\n----------------------------------------\n";
std::cout << T_des.format(CleanFmt) << sep;
```