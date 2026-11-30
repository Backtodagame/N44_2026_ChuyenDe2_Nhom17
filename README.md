# N44_2026_ChuyenDe2_Nhom17
Mobility-aware for Air-Ground Integrated Network (AGIN). Phương pháp nhận thức tính di động cho mạng truyền thông tích hợp bầu trời - mặt đất.
Mục tiêu của dự án là nghiên cứu phương pháp nhận thức tính di động nhằm nâng cao hiệu năng truyền thông giữa UE/UAV bằng cách sử dụng mạng truyền thông tích hợp bầu trời – mặt đất trong các hệ thống 5G/ B5G. Đề tài tập trung trọng tâm vào thuật toán học tăng cường sâu đa tác tử (Multi-Agent Deep Reinforcement Learning - MADRL) để tối ưu vị trí các UAV trong môi trường động để cải thiện chất lượng dịch vụ. Cụ thể đề tài hướng đến các mục tiêu sau: 
1. Xây dựng mô hình truyền thông UE/UAV tích hợp mạng bầu trời – mặt đất trong môi trường động; 

2. Thiết kế thuật toán MADRL nhằm tối ưu vị trí cho các UAV theo thời gian thực nhằm cải thiện chất lượng kết nối; 

3. Đánh giá hiệu năng hệ thống theo tiêu chí thông lượng, vùng phủ sóng, và độ ổn định. Đồng thời so sánh với các thuật toán tham chiếu.

Với ý nghĩa nâng cao hiệu năng mạng truyền thông trong mạng truyền thông vệ tinh, hệ thống hướng đến mục tiêu trở thành một phương pháp nghiên cứu về tính ứng dụng của Trí tuệ nhân tạo trong cải thiện hiệu năng cho mạng 5G/B5G.

# Thông tin nổi bật
1. Kiến trúc AGIN (AGIN Architecture)
![Architecture](assets/AGIN%20architecture.png)

2. Tệp train của dự án gồm 2 tệp

a. Tệp train chứa nhận thức về bản đồ mây cho UAV (vector trạng thái đầy đủ): train_with_cloud.py

b. Tệp train không chứa nhận thức về bản đồ mây cho UAV (vector trạng thái bỏ đi vector bản đồ mây): train_without_cloud.py

3. Biểu đồ phần thưởng (Episode Reward)
![Architecture](assets/training_learning_curve.png)

4. Đánh giá mô hình qua việc chạy mô phỏng (Evaluate model via test phase)

a. Clip Demo 

![App Demo](assets/trained_uav_policy.gif)


b. Các kết quả đáng chú ý (Outstanding results)

- Kết quả test
![Architecture](assets/evaluation_metrics.png)

- Tổng RUAV vs CFSO của 3 UAV
![Architecture](assets/total_RUAV_CFSO.png)

- So sánh RUAV và CFSO riêng cho từng UAV
![Architecture](assets/individual_RUAV_CFSO.png)


- So sánh thuật toán với 2 thuật toán tham chiếu (UAV không nhận thức về bản đồ mây, và không triển khai UAV)
![Architecture](assets/compare_baseline1.png)

![Architecture](assets/compare_baseline2.png)

# Tài liệu tham khảo

[1] G. Giambene, S. Kota, and P. Pillai, “Satellite–5G integration: A network perspective,”
IEEE Network, vol. 32, no. 5, pp. 25–31, 2018.

[2] Z. Xiao et al., "LEO Satellite Access Network (LEO-SAN) Toward 6G: Challenges and Approaches," in IEEE Wireless Communications, vol. 31, no. 2, pp. 89-96, April 2024.

[3] M. M. Azari, S. Solanki, S. Chatzinotas, O. Kodheli, H. Sallouha, A. Colpaert, J. F. Mendoza Montoya, S. Pollin, A. Haqiqatnejad, A. Mostaani, E. Lagunas, and B. Ottersten, “Evolution of non-terrestrial networks from 5G to 6G: A survey,” IEEE Communications Surveys & Tutorials, vol. 24, no. 4, pp. 2633–2672, 2022.

[4] W. Hurst, S. Evmorfos, A. Petropulu, and Y. Mostofi, “Uncrewed vehicles in 6G networks: A unifying treatment of problems, formulations, and tools,” Proceedings of the IEEE, pp.1–35, 2025.

[5] H. D. Le, H. D. Nguyen, C. T. Nguyen, and A. T. Pham, “FSO-based space–air–ground integrated vehicular networks: Cooperative HARQ with rate adaptation,” IEEE Transactions on Aerospace and Electronic Systems, vol. 59, no. 4, pp. 4076–4091, 2023.

[6] M. A. Khalighi and M. Uysal, “Survey on free-space optical communication: A communication theory perspective,” IEEE Communications Surveys & Tutorials, vol. 16, no. 4, pp. 2231–2258, 2014.

[7] C. Lee, I. Bang, T. Kim, H. Lee, B. Chul Jung, and S. Ho Chae, “Multi-agent deep reinforcement learning-based handover strategy for LEO satellite networks,” IEEE3 Communications Letters, vol. 29, no. 5, pp. 1117–1121, 2025.

[8] Liu X, Lv L, Yang Q. LEO-Satellite-Assisted UAV Path Optimization for Space–Air-Ground Internet of Remote Things Networks.Space Sci. Technol. 2025;5: Article 0280. https://doi.org/10.34133/space.0280.

[9] A. H. Arani, P. Hu and Y. Zhu, "HAPS-UAV-Enabled Heterogeneous Networks: A Deep Reinforcement Learning Approach," in IEEE Open Journal of the Communications Society, vol. 4, pp. 1745-1760, 2023.

[10] T. V. Nguyen, H. D. Le, V. Mai, S. R., and A. T. Pham, “Deep reinforce-ment learning for uav placement over mixed fso/rf-based non-terrestrial networks,” in 2024 IEEE VTS Asia Pacific Wireless Communications Symposium (APWCS), 2024, pp. 1–5.

[11] https://github.com/minhnguyen27823/SAGIN-problem-optimization

[12] M. Volodymyr et al., “Human-level control through deep reinforcement learning,” Nature, vol. 518, pp. 529–533, 2015.

[13] T. Camp, J. Boleng, and V. Davies, “A survey of mobility models for ad hoc network research,” Wireless Communications and Mobile Computing, vol. 2, no. 5, pp. 483–502, 2002.

[14] A. Al-Hourani, S. Kandeepan, and S. Lardner, “Optimal LAP altitude for maximum coverage,” IEEE Wireless Communications Letters, vol. 3, no. 6, pp. 569–572, 2014.

[15] I. I. Kim, B. McArthur, and E. Korevaar, “Comparison of laser beam propagation at 785 nm and 1550 nm in fog and haze for optical wireless communications,” in Proc. SPIE 4214, Optical Wireless Communications III, pp. 26–37, 2001.
