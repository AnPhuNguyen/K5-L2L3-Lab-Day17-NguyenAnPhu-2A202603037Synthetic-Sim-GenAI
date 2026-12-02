# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang chiếm phần lớn khung hình; một người đi bộ băng qua khá rõ. Cảnh tối, mặt đường trông tương đối khô và không thấy mưa rơi rõ.
- Nhận xét nhãn: Box và mask của bus/person bám sát vật thể nhìn thấy; xe khác không thấy rõ để đánh giá. Ảnh phù hợp làm mẫu cơ bản nhưng người đi bộ khá nhỏ so với xe buýt.
- Cần cải thiện kịch bản: Giữ một frame đối chứng thời tiết khô, đồng thời sinh frame cùng bố cục có mưa nhìn thấy và mặt đường ướt; đổi vị trí/thời điểm người ló ra khỏi xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bus ở rất gần và lấp gần hết chiều ngang; cành cây chồng lên phần nóc, người đứng sát đầu xe. Ánh sáng tối, đường không thể hiện mưa rõ.
- Nhận xét nhãn: Box/mask bus và person nhìn chung khớp; người còn thấy đủ để nhận diện dù ở sát xe. Cành cây không thuộc lớp nhãn nên không cần box.
- Cần cải thiện kịch bản: Bổ sung khoảng cách bus xa hơn và người ở nhiều pha trước/sau khi ló khỏi bus; tạo bản mưa có giọt mưa hoặc nước đọng rõ thay vì chỉ tăng độ tối.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Một người băng qua trước bus nằm ngang đường; nền phố có nhà và đèn nhưng giao thông thưa. Không thấy dấu hiệu mưa rõ, mặt đường khá khô.
- Nhận xét nhãn: Box/mask bus và person khớp với vật thể; không thấy xe con đủ rõ để nhận xét thiếu nhãn. Kịch bản chỉ có một người nổi bật.
- Cần cải thiện kịch bản: Tạo thêm người ở làn đối diện và người bị bus che một phần; giữ cấu hình camera nhưng thay đổi mật độ xe và thời tiết để phân biệt cảnh mưa với cảnh khô.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bus bị cây che một phần ở phía trái; người đi bộ ở gần đầu xe và có xe con màu đỏ ở phía sau. Đèn đường sáng nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box/mask của bus, person và car đều tương ứng vật thể nhìn thấy; vị trí người gần cây/xe tạo ca che khuất hữu ích, nên kiểm tra ranh mask tại vùng chồng lấp.
- Cần cải thiện kịch bản: Giữ cảnh có vật cản nhưng thay cây bằng nhiều kiểu che khuất (cột, bus, xe con); sinh thêm mức che khuất nhẹ/vừa/nặng có visibility khác nhau.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn và gần camera, người đi qua ở giữa; một xe khác chỉ lộ thành vệt rất mỏng sát mặt đường. Cảnh tối, không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus và person rõ; box car cao khoảng vài pixel nên gần như không hữu ích và khó xác minh lớp bằng ảnh xem nhanh. Nên cân nhắc bỏ vật thể quá nhỏ khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Đặt bus ở nhiều khoảng cách; điều khiển xe con để có một số mẫu hiện rõ đủ kích thước, thay vì chỉ lọt một dải nhỏ dưới/qua bus.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Một người đi ngang giữa bus và camera; nền đường/nhà khá đơn giản, không có xe con nổi bật. Ánh sáng ban đêm, mặt đường không cho thấy mưa rõ.
- Nhận xét nhãn: Box và mask của bus/person bám khá sát; không có vật thể lớp car rõ ràng bị bỏ sót. Nhãn đúng nhưng nội dung gần trùng nhiều ảnh khác.
- Cần cải thiện kịch bản: Thay đổi người đi bộ (dáng vóc, trang phục, hướng đi) và thêm một xe con ở xa hoặc sát mép khung hình; tạo biến thể đường ướt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Người đi qua trước bus; có xe con bị cắt ở mép trái và một xe rất thấp sát mặt đường. Cảnh phố có đèn, không thấy mưa rơi.
- Nhận xét nhãn: Box bus/person và xe ở mép trái nhìn hợp lý; box car thấp khoảng 18 px nên khó học và cần cân nhắc lọc theo ngưỡng kích thước. Đây là một ví dụ có traffic đa dạng hơn nhóm chỉ có bus/người.
- Cần cải thiện kịch bản: Giữ xe cắt mép làm ca biên nhưng bổ sung xe có kích thước/visibility cao hơn; đặt người ở các vị trí khác nhau thay vì luôn giữa bus.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Người đi bộ ở gần đuôi bus và cột bê tông; một xe khác chỉ lộ một phần rất nhỏ sát nền. Ánh sáng đèn tạo phản quang cục bộ nhưng không đủ chứng minh trời mưa.
- Nhận xét nhãn: Box/mask bus và person nhìn chung đúng; box car rất dẹt (khoảng 38×9 px), khó dùng để học lớp xe. Cần rà lại vùng người gần bus/cột nếu dùng làm ví dụ che khuất.
- Cần cải thiện kịch bản: Sinh ca người bị cột hoặc bus che ở các mức rõ ràng, đồng thời loại/đổi xe quá nhỏ thành xe nhìn thấy đủ thân.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus chắn ngang làn, người đi bộ tương đối rõ; nền nhà/cửa sổ khác các ảnh khu dân cư nhưng không có traffic đáng kể. Mặt đường không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus và person khớp với ảnh; không thấy xe con rõ để nhận xét thiếu nhãn. Người có đủ diện tích nhưng vẫn là một mẫu người đơn lẻ.
- Cần cải thiện kịch bản: Thêm xe chạy phía sau bus và người đi bộ thứ hai; đặt biến thể mưa/ướt cùng góc máy để kiểm tra tác động thời tiết.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Người ở sát khu vực bánh sau bus, giữa đường và lề cong; nền có cây/nhà thấp. Không có mưa nhìn thấy, đường khá khô.
- Nhận xét nhãn: Box/mask bus và person bám vật thể; người nằm gần bánh xe nhưng vẫn tách được khỏi bus. Không thấy xe khác đủ rõ.
- Cần cải thiện kịch bản: Tạo thêm frame người vừa ló khỏi đuôi xe và frame đang băng qua làn; thêm thay đổi độ ướt và mật độ giao thông thay vì lặp cảnh chỉ có một người.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Một người đi ngang trước bus, nền dân cư thấp và cây; vùng đèn phản chiếu nhẹ trên mặt đường nhưng không thấy mưa. Bus vẫn chiếm phần lớn khung hình.
- Nhận xét nhãn: Box/mask person và bus khá sát, người không bị che đáng kể; không có xe con rõ. Nhãn tốt cho ca cơ bản nhưng ít khó hơn mục tiêu che khuất.
- Cần cải thiện kịch bản: Thêm biến thể người bị bus che một phần và nhiều hướng băng qua; kiểm soát wetness để có ảnh mưa thực sự thay vì chỉ phản quang đèn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus lớn và gần; người đi bộ chồng lên khu vực bánh xe nên ranh giới giữa hai lớp cần chú ý. Nền phố có nhà cao hơn, không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus và person được tách riêng, nhìn chung đúng; vùng chồng lấp là ca cần đối chiếu kỹ mask, không chỉ box. Không thấy xe con rõ.
- Cần cải thiện kịch bản: Sinh nhiều frame với người ở trước, sau và cạnh bus ở các mức visibility; thêm bus xa/gần để tránh mọi bus đều chiếm gần hết ảnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Một người qua đường trước bus; có xe con bị khuất/ở sát bus và một dấu xe rất mỏng gần mặt đường. Đèn chiếu sáng mạnh, nhưng không thấy mưa rơi.
- Nhận xét nhãn: Box/mask bus/person hợp lý; hai car có vùng nhìn thấy nhỏ, đặc biệt một box chỉ khoảng 80×6 px, nên cần cân nhắc giữ làm ca biên hay lọc vì quá ít pixel.
- Cần cải thiện kịch bản: Bổ sung xe con hiện rõ và traffic nền có chủ đích; tạo ca che khuất xe với box đủ lớn để phân biệt với các vệt vài pixel.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi ngang trước bus, có xe con màu đỏ ở phía phải; đường và tường đá tạo nền khác một số ảnh khác. Không có mưa nhìn thấy.
- Nhận xét nhãn: Box/mask của bus, person và car bám các vật thể; xe con ở xa nhưng vẫn đủ rõ. Đây là frame có nhiều lớp mục tiêu hơn nhóm cơ bản.
- Cần cải thiện kịch bản: Giữ một số xe nền như vậy nhưng thay đổi vị trí/tốc độ tương đối; thêm người thứ hai và mặt đường ướt có mưa rõ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người ở sát đầu bus bên phải; có xe con đỏ một phần ở phía sau bus. Đường có vệt sáng từ đèn nhưng không xác nhận được là mưa.
- Nhận xét nhãn: Box/mask bus, person và car nhìn chung đúng; xe con bị bus che một phần nên mask/box theo phần nhìn thấy là phù hợp. Người sát bus tạo tình huống gần che khuất.
- Cần cải thiện kịch bản: Thêm frame xe con/person bị che rồi lộ ra theo thời gian; tạo thêm mức mưa và wetness dễ nhận biết, đồng thời đa dạng vị trí người.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người với trang phục/vị trí khác nhau: một người cạnh bus và một người ở lề; đây là một trong số ít ảnh có hơn một người. Cảnh tối nhưng đường không thấy mưa rõ.
- Nhận xét nhãn: Cả hai person đều có box/mask; bus cũng được bao đúng. Người thứ hai ở lề, không nhất thiết đang băng qua nên nhãn person vẫn đúng nhưng cần phân biệt vai trò trong nhận xét.
- Cần cải thiện kịch bản: Tăng số frame có nhiều người và cho ít nhất một người thật sự ló ra từ sau bus/băng qua; bổ sung nhóm tuổi, vóc dáng và tư thế khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ ở sát đầu/đuôi bus phía trái, thân người vẫn nhìn thấy; bus chiếm phần lớn ảnh, nền là hàng rào và nhà thấp. Không thấy mưa.
- Nhận xét nhãn: Box/mask bus/person phù hợp; đây là vị trí người gần mép xe nhưng chưa phải che khuất mạnh. Không thấy car rõ để nhận xét.
- Cần cải thiện kịch bản: Dịch người ra sau bus để có frame chỉ thấy một phần rồi frame lộ rõ; thêm góc và cự ly bus khác nhau.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus lớn chắn ngang khung, người băng qua ở vùng giữa; có vạch đường và nền cây/hàng rào. Giao thông thưa, không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus và person bám vật thể; người đủ rõ nhưng còn nguyên vẹn, chưa tạo tình huống bị che. Không có xe con nổi bật.
- Cần cải thiện kịch bản: Thêm vật thể xe chạy và các pha người bị bus che một phần; tạo đối chứng đường khô/ướt với cùng bối cảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Người đi qua tại nút giao có đèn tín hiệu; phản chiếu đèn trên đường gợi mặt đường ẩm nhưng không thấy hạt mưa. Bus nằm ngang đường, traffic khác ít.
- Nhận xét nhãn: Box/mask bus/person khớp; không thấy lớp car rõ trong ảnh. Không nên kết luận chỉ từ phản quang rằng đây là ảnh mưa.
- Cần cải thiện kịch bản: Tạo bản có mưa rơi nhìn thấy, nước bắn/vệt gạt mưa và mặt đường ướt rõ; giữ thêm một bản cùng cảnh khô để so sánh.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Người ở gần đầu bus dưới mái/công trình có kết cấu dày; kiến trúc khác cảnh đường mở, ánh sáng đèn khá mạnh. Không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus và person nhìn phù hợp; người còn rõ trên nền sáng. Không có car nổi bật, nên frame thiên về nhận diện bus/person.
- Cần cải thiện kịch bản: Giữ kiến trúc mái che làm biến thể nền nhưng thêm mưa/ướt; thay đổi vị trí người để tránh lặp lại tư thế đứng cạnh đầu bus.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bus rất gần camera, một người băng qua sát xe và một xe con bị cắt ở mép trái. Cảnh có nhiều mục tiêu hơn phần lớn lô, nhưng không thấy mưa.
- Nhận xét nhãn: Box/mask bus, person và car nhìn khớp; xe con bị cắt khung nhưng phần nhìn thấy đủ lớn để giữ làm ca biên. Car rất nhỏ sát nền nếu có box cần cân nhắc.
- Cần cải thiện kịch bản: Tăng mẫu có xe nền rõ và xe bị cắt mép ở nhiều hướng; thay đổi cự ly bus/người và tạo biến thể mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột bê tông che một phần lớn bus; người ở vùng sáng cạnh xe nên vẫn nhận ra được. Bối cảnh mái che khác cảnh đường mở, không thấy mưa.
- Nhận xét nhãn: Box bus chỉ bao phần nhìn thấy và mask phân biệt được vùng bị cột che; person có box riêng. Đây là mẫu che khuất có giá trị, cần giữ.
- Cần cải thiện kịch bản: Tạo thêm các mức cột che bus/người và nhiều vị trí che; bổ sung frame người đi từ sau bus thay vì chỉ đứng cạnh cột.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Một người đi qua trước bus dưới mái/công trình có đèn; nền sáng, ít xe khác. Không thấy mưa và mặt đường không ướt rõ.
- Nhận xét nhãn: Box/mask bus/person rõ, người không bị che nhiều; không có lớp car nổi bật. Kịch bản dễ hơn ca nguy hiểm mục tiêu.
- Cần cải thiện kịch bản: Thêm xe con/xe buýt phụ và người xuất hiện từ sau vật cản; thay đổi ánh sáng và thời tiết trong cùng kiểu nền.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột tối che phần lớn người và một phần bus; người có độ tương phản thấp nên khó quan sát. Không thấy dấu hiệu mưa rõ.
- Nhận xét nhãn: Box person có trong overlay nhưng vùng mask chồng lên cột tối, khó xác nhận bằng mắt ranh giới phần thực sự nhìn thấy; cần kiểm tra lại mask/visibility trước khi dùng làm mẫu occlusion. Box bus theo phần lộ ra.
- Cần cải thiện kịch bản: Giữ ca che khuất nhưng tạo mức che vừa và nặng riêng; đảm bảo mask chỉ gán phần nhìn thấy và ghi đúng visibility, đồng thời có frame người ló ra rõ hơn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch qua đường, bus tối và người ở gần đầu xe; xe con chỉ lộ một phần ở bên phải. Bối cảnh tối mạnh, không thấy mưa rơi.
- Nhận xét nhãn: Box/mask bus/person ổn; car có box theo phần nhìn thấy nhưng kích thước/visibility thấp nên cần kiểm tra độ hữu ích. Người vẫn nhận diện được dù cảnh tối.
- Cần cải thiện kịch bản: Sinh biến thể tăng sáng có kiểm soát và biến thể mưa; giữ cả mức tối này như ca khó nhưng tăng số ảnh có người/xe nhìn thấy rõ hơn.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Người đi qua trước bus dưới giàn kết cấu; có một xe ở rất xa sát mép trái, gần như chỉ là vài pixel. Không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus/person khớp; box car khoảng 9×4 px không cung cấp đủ hình dạng để nhận diện và nên loại hoặc ghi là ngoài ngưỡng dùng. Người có diện tích tốt.
- Cần cải thiện kịch bản: Đặt xe nền đủ gần/đủ lớn để có box hữu ích; thay đổi bối cảnh đường mở và thêm các trạng thái mưa/ướt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh rất tối; cột tiền cảnh che phần lớn bus và che người ở sát mép cột. Mưa không thể hiện rõ, tương phản người thấp.
- Nhận xét nhãn: Bus có box theo phần lộ ra; person được gán nhãn nhưng silhouette lẫn vào cột tối nên cần kiểm tra mask và visibility (metadata hiện báo visibility 1.00). Đây là chỗ cần đối chiếu kỹ, không nên mặc định nhãn hoàn hảo.
- Cần cải thiện kịch bản: Sinh lại ca tương tự với người/cột có tương phản đủ kiểm tra, gồm mức visibility thấp và trung bình; giữ thêm ảnh sáng hơn làm đối chứng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người: một người gần bus và một người ở xa trên đường; nền là nút phố có nhà cao tầng. Mặt đường phản sáng nhẹ nhưng không xác nhận được mưa.
- Nhận xét nhãn: Cả hai person đều có box/mask riêng, gồm người ở xa nhỏ hơn; bus cũng được gán đúng. Nên rà box người xa để chắc mask không lẫn nền, nhưng đây là biến thể đa người hữu ích.
- Cần cải thiện kịch bản: Tăng số cảnh nhiều người với khoảng cách/kích thước khác nhau; thêm mưa nhìn thấy và xe con/traffic để kiểm tra mật độ đông hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus chắn ngang, một người đi qua ở vùng bánh sau; nền có vạch đường và đèn tín hiệu. Hình khá tối, không thấy mưa rơi.
- Nhận xét nhãn: Box/mask bus và person khớp với hai vật thể chính; không thấy người/xe khác đủ rõ bị bỏ sót. Đây vẫn là một người đi bộ đơn lẻ, ít traffic.
- Cần cải thiện kịch bản: Thêm người ló ra phía sau bus và xe con ở nền; đa dạng pha chuyển động và điều kiện mưa thay vì chỉ đổi vị trí người trong cảnh tương tự.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Một người ở sát đầu bus, tường đá và đèn chiếu sáng tạo nền tối; có xe chỉ hiện thành dải mỏng gần chân bus. Không thấy mưa rõ.
- Nhận xét nhãn: Box/mask bus/person nhìn đúng; box car thấp khoảng 11 px và visibility thấp nên khó dùng làm ví dụ car. Không có dấu hiệu nhãn person bị thiếu.
- Cần cải thiện kịch bản: Tăng kích thước/visibility xe nền hoặc bỏ qua theo ngưỡng; bổ sung frame có mưa/đường ướt và người ở nhiều vị trí, hướng đi.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  + chỉ có một mẫu người đi qua đường trong kịch bản trên, không có đa dạng; phần lớn ảnh chỉ có một người nổi bật và ít pha ló ra/bị che rồi băng qua.
  + Mưa không thể hiện rõ trong ảnh; nhiều mặt đường trông khô hoặc chỉ phản chiếu đèn, nên chưa kiểm chứng được điều kiện mưa 42.
  + Bus thường chiếm phần lớn khung hình, xe nền thưa và một số nhãn car chỉ còn vài pixel; nền có thay đổi nhưng góc nhìn/tương quan bus-người lặp lại.
- Tình huống còn thiếu: 
  + Nhiều người với vóc dáng/trang phục/tư thế khác nhau; trẻ em và người bị che khuất ở các mức nhẹ-vừa-nặng; xe con hiện rõ và nhiều mật độ traffic.
  + Mưa nhìn thấy, đường ướt có phản chiếu, sương/đèn ngược sáng; nhiều cự ly/góc đặt bus và vị trí người; một số cảnh ngày/hoàng hôn làm đối chứng.
- Đề xuất kịch bản cho lần chạy sau: Giữ một nhóm baseline S-01 để so sánh; thêm biến thể seed/bối cảnh và điều khiển riêng mưa + wetness để mưa hiện rõ. Randomize khoảng cách/góc bus, vị trí và pha băng qua của nhiều pedestrian, mật độ xe; lưu một chuỗi frame cùng tình huống để kiểm tra lúc người còn bị che và lúc đã lộ ra. Đặt ngưỡng kích thước tối thiểu cho nhãn car/person quá nhỏ, đồng thời rà lại mask/visibility ở các ảnh có cột hoặc bus che khuất.
