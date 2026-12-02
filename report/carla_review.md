# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư đô thị thoáng về đêm/chập tối (khớp độ cao mặt trời −8°), mặt đường phản chiếu ẩm nhưng không thấy hạt mưa rơi hay sương mù như tham số `Mưa 42, Sương 12` của S-01. Xe buýt Fuso Rosa nằm chắn ngang khoảng 10–12 m, bánh trước hơi hở nhẹ khỏi mặt đường (lơ lửng nhẹ, thiếu bóng tiếp xúc), người đi bộ `person #3` mặc đồ bảo hộ vàng-nâu đứng hoàn toàn phía trước thân xe ở vùng sáng đèn pha, không có xe con nào khác hiển thị trong khung hình.
- Nhận xét nhãn: Có 2 nhãn hiển thị là `bus #1` (`579×242 px`, `vis=0.986`) và `person #3` (`42×128 px`, `vis=1.0`) khớp sát biên người và xe; riêng góc phải của box `bus #1` có khoảng nền trống nhỏ do gương chiếu hậu phải vươn ra ngoài. Ngoài ra có 14 object (`car`/`person`) bị gán `bbox_xywh = null` vì bị xe buýt che khuất hoặc nằm ngoài vùng nhìn; không bỏ sót vật thể nhìn thấy.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa rơi và vệt nước trên kính/mặt đường để khớp `Mưa 42`; hiệu chỉnh va chạm tiếp đất (`ground snap`) cho bánh trước xe buýt; đặt người đi bộ xuất hiện ở mép đầu/đuôi xe để tạo ca che khuất bán phần thay vì đứng lộ 100% trước thân xe, đồng thời bổ sung xe con hiển thị trong tầm nhìn camera.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp kẹp giữa dải cây bên trái và tường chắn bê tông bên phải, ánh sáng đèn đường phía trên tạo bóng phản chiếu mặt đường ẩm nhưng không thấy hạt mưa rơi. Lỗi nặng: phần đuôi xe buýt trèo lên vỉa hè trái và **đâm xuyên qua thân cây** (`clipping`), còn đầu xe nằm sát bức tường bê tông phải; `person #3` đứng ngay trước bánh trước, không có xe khác xuất hiện.
- Nhận xét nhãn: Gồm `bus #1` (`659×271 px`, `vis=0.938` do tán lá/thân cây che một phần phía sau) và `person #3` (`48×145 px`, `vis=1.0`); mask và box ôm sát phần nhìn thấy, không thiếu nhãn vật thể hiển thị. Trong `objects.json` có tới 39 object `null` bị che/ngoài khung hình, cho thấy mật độ spawn phía sau rất lớn nhưng không lọt vào tầm nhìn hữu ích.
- Cần cải thiện kịch bản: Kiểm tra vùng trống hai bên đường (`clearance/collision check`) trước khi đặt xe buýt chắn ngang để không đâm xuyên cây và không chặn sát tường; giảm góc xoay ngang tuyệt đối ở đường hẹp hoặc chuyển ra ngã tư rộng hơn và thêm xe chạy trước camera.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có cột đèn giao thông (đèn đỏ phía phải), mặt đường ẩm có độ mờ sương nhẹ ở hậu cảnh và vài vệt mưa rất mảnh phía bên trái nhưng vẫn mờ nhạt so với `Mưa 42`. Xe buýt đặt hợp lý giữa giao lộ, người đi bộ `person #3` vẫn là mẫu nhân vật cũ lặp lại, băng qua ngay giữa thân xe; thiếu hoàn toàn xe con và các phương tiện khác quanh ngã tư.
- Nhận xét nhãn: Hai nhãn hiển thị `bus #1` (`569×240 px`, `vis=0.987`) và `person #3` (`40×120 px`, `vis=0.999`) chuẩn xác, sát mask, có 5 object `null` không hiển thị; không phát hiện vật thể bị sót nhãn.
- Cần cải thiện kịch bản: Thay đổi blueprint người đi bộ (độ tuổi, trang phục tối/sáng khác nhau) và cho người bước ra từ mép sau/trước xe buýt (`vis` khoảng 0.3–0.7); tăng mật độ xe thực sự lọt vào góc nhìn camera tại ngã tư rộng này để đạt yêu cầu S-01.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường cong có cây bên trái, tường bê tông phía phải và dãy nhà tầng trên cao; trời tối, mặt đường phản chiếu sáng, không rõ hạt mưa. Đuôi xe buýt đè lên lề đường trái sát gốc cây và tán lá; `person #3` đang đi bộ **trên vỉa hè/mép lề đường** phía đuôi xe buýt chứ chưa băng qua lòng đường trước xe; có 1 xe coupe đỏ chạy phía đường nhánh bên phải đúng yêu cầu có xe khác trong cảnh.
- Nhận xét nhãn: Gồm 3 nhãn: `bus #1` (`533×230 px`, `vis=0.926` do tán lá che một góc), `person #3` (`44×123 px`, `vis=1.0`) và `car #16` (`129×39 px`, `vis=1.0`); cả 3 mask và box đều rất khít vật thể, kèm 34 object `null` bị che/ngoài góc máy. Không thiếu nhãn nào.
- Cần cải thiện kịch bản: Đặt vị trí spawn người đi bộ vào lòng đường ở đầu hoặc đuôi xe buýt để đúng tình huống băng qua đường nguy hiểm; tránh spawn xe buýt quá sát hàng cây trên vỉa hè trái và tăng thêm hiệu ứng hạt mưa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường phố có vỉa hè lát gạch rộng và các chậu hoa bên phải, các tòa nhà cao tầng ở xa; bánh trước xe buýt hơi chạm lên mép vỉa hè phải và bánh sau có cảm giác chạm đất chưa tự nhiên; không thấy hạt mưa rơi. `person #3` đứng ở chính giữa thân xe (`vis=1.0`), ngoài ra có ánh đèn hậu hắt dưới gầm xe buýt và một khối đỏ nhỏ phía xa góc phải quảng trường.
- Nhận xét nhãn: Gồm `bus #1` (`713×316 px`, `vis=0.987`), `person #3` (`46×156 px`, `vis=0.999`) và `car #4` (`77×5 px`, `vis=0.012`). Box `car #4` chỉ là một vệt dẹt 5 pixel dưới gầm xe buýt (385 px², che gần 99%) — mắt người không thể nhận diện là ô tô nên **cần lọc bỏ**; 9 object `null` ẩn sau xe buýt.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu kỳ `min_visible >= 0.15` và `min_area_px2 >= 400` để loại bỏ các vệt gầm xe như `car #4`; giữ xe buýt nằm gọn trong lòng đường không leo mép vỉa hè và thêm xe đi cùng/ngược chiều hiển thị rõ ràng.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong cạnh tường chắn bên trái và nhà dân mái đỏ bên phải, có sương nhẹ ở xa nhưng vẫn thiếu hạt mưa rơi. Xe buýt đặt hơi gần (~10 m) chắn ngang hết chiều ngang hai làn đường, phần đầu sát vỉa hè phải; `person #3` vẫn là cùng một nhân vật đứng trước cửa xe buýt, hoàn toàn vắng bóng xe cộ khác trong khung hình.
- Nhận xét nhãn: Chỉ có `bus #1` (`628×255 px`, `vis=0.985`) và `person #3` (`44×138 px`, `vis=1.0`), cả hai đều bám sát mask; gương chiếu hậu phải làm box xe buýt rộng thêm một chút ở mép trên-phải; 10 object `null` không nhìn thấy; không sót nhãn.
- Cần cải thiện kịch bản: Đa dạng hóa góc đặt xe buýt (lệch chéo 20–35° thay vì luôn vuông góc 90°), thay đổi trang phục/dáng người đi bộ và đặt người mới ló ra từ phía mũi hoặc đuôi xe, đồng thời tăng số xe lưu thông lọt vào trường nhìn camera.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngã tư cạnh tòa nhà gạch đỏ bên phải và vỉa hè rộng bên trái; cảnh tối vừa, mặt đường phản chiếu ẩm nhưng thiếu hạt mưa. Có xe sedan xanh đen phía bên trái nhưng **đang chạy hẳn lên trên vỉa hè**, còn đuôi xe buýt trèo nhẹ lên mép vỉa hè; `person #3` đi bộ phía trước thân xe và có phần gầm/đèn hậu một xe khác lấp ló dưới gầm xe buýt.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`554×228 px`, `vis=0.986`), `person #3` (`38×119 px`, `vis=1.0`), `car #12` (`207×71 px`, `vis=0.935`, cắt biên trái chính xác) và `car #7` (`82×18 px`, `vis=0.183`) lộ khe bánh/cản dưới gầm xe buýt. Nhãn `car #7` diện tích 1.476 px² nhưng chỉ thấy khe gầm rất mảnh dưới thân xe — nên cân nhắc **lọc bỏ** nếu ngưỡng `min_visible >= 0.20` hoặc giữ làm ca che khuất cực nặng nếu cần test độ khó; 10 object `null`.
- Cần cải thiện kịch bản: Sửa đường dẫn/spawn để xe con `car #12` chạy đúng làn đường thay vì trèo lên vỉa hè; đặt `car #7` ló đầu/đuôi ra phía sau hoặc trước xe buýt cho hợp lý hơn thay vì lộ mỗi khe gầm; bổ sung hạt mưa rơi.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh **bên trong hầm chui/đường hầm** tường gạch men trắng và trụ bê tông dày — hoàn toàn không thể hiện được thời điểm mặt trời −8°, mưa 42 hay sương 12 của kịch bản S-01 (trần hầm sáng mạnh, mặt đường lại phản chiếu bóng loáng quá mức). Đuôi xe buýt kê sát trụ bê tông trái và mũi xe sát vỉa hè tường hầm phải; `person #3` đứng gần bánh sau trong tư thế quen thuộc.
- Nhận xét nhãn: Gồm `bus #1` (`606×260 px`, `vis=0.986`), `person #3` (`49×138 px`, `vis=1.0`) và `car #2` (`38×9 px`, `vis=0.031`). Box `car #2` chỉ là một vạch mảnh 342 px² lấp ló dưới cản sau xe buýt và bị chân `person #3` che ngang — **cần lọc bỏ** vì `vis=0.031` và cao chỉ 9 px; 18 object `null`.
- Cần cải thiện kịch bản: Loại bỏ các vị trí spawn trong đường hầm kín khỏi tập kịch bản thời tiết mưa/chập tối S-01 vì ánh sáng trần hầm triệt tiêu điều kiện môi trường cần mô phỏng; đồng thời lọc bỏ các nhãn gầm xe có `visibility < 0.15` hoặc `area < 400 px²`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước khu nhà nhiều tầng gắn cục nóng điều hòa màu trắng bên phải; bầu trời tối, đường ẩm, không thấy hạt mưa rơi hay sương. Bánh trước xe buýt trèo lên mép vỉa hè bên phải gần lối đi bộ; `person #3` đứng giữa mũi và thân xe (`vis=1.0`), không có xe con nào khác xuất hiện trong khung hình.
- Nhận xét nhãn: Gồm `bus #1` (`614×275 px`, `vis=0.988`) và `person #3` (`43×133 px`, `vis=1.0`) bám sát biên pixel; 6 object `null` ẩn phía sau; không thiếu nhãn vật thể nào.
- Cần cải thiện kịch bản: Ràng buộc xe buýt dừng trong phạm vi lòng đường (không leo lề phải), đa dạng hóa nhân vật người đi bộ và hướng di chuyển (đi từ phải sang trái từ sau mũi xe hoặc từ trái sang phải), thêm xe khác xuất hiện hai bên khung hình.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu dân cư có bãi cỏ xanh và nhà mái ngói hai bên; góc camera nhìn hơi chéo từ khúc cua, mặt đường phía trước hơi khô và có vệt ghép lưới tam giác (`shading artifact`) ở góc dưới trái, không có hạt mưa rơi. Bánh trước xe buýt lao lên hẳn trên thảm cỏ vỉa hè phải, thân sau hơi hổng trên mặt đường dốc; `person #3` đứng sát bánh sau.
- Nhận xét nhãn: Có `bus #1` (`604×255 px`, `vis=0.98`) và `person #3` (`45×129 px`, `vis=1.0`) ôm khít vật thể, kèm 3 object `null` ẩn phía sau; không có lỗi sót nhãn hay nhãn rác.
- Cần cải thiện kịch bản: Không spawn xe buýt chắn ngang ngay tại khúc cua hẹp nơi đầu xe dễ leo lên bãi cỏ; kiểm tra độ bám mặt đường (`wheel grounding`) và bổ sung mưa rơi thực tế cũng như mật độ xe khác trên đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai làn cạnh tường gạch và hàng cây rụng lá bên phải, cột đèn chiếu sáng hai bên; mặt đường lộ rõ các ô vuông ghép texture (`tiling artifact`) ở nửa dưới khung hình và không có hạt mưa rơi. Bánh trước xe buýt đè sát vạch/lề cỏ bên phải, `person #3` bước trước thân xe (`vis=1.0`), không có xe con nào xuất hiện (chỉ có 1 object `null`).
- Nhận xét nhãn: Gồm `bus #1` (`544×239 px`, `vis=0.989`) và `person #3` (`38×115 px`, `vis=1.0`) chuẩn xác, sát mask, không thừa hay thiếu nhãn.
- Cần cải thiện kịch bản: Bật hiệu ứng hạt mưa + vũng nước phản chiếu tự nhiên hơn để che bớt lỗi ô vuông mặt đường; tăng số lượng xe spawn trong bán kính gần camera thay vì để khung hình trống trơn ngoài xe buýt và 1 người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố đô thị có tòa nhà ban công nhiều tầng bên phải; xe buýt nằm tương đối gần camera (`680×302 px`), bánh sau hơi nhô sang mép vỉa hè trái; không thấy hạt mưa rơi, độ ẩm mặt đường vừa phải. `person #3` vẫn lặp nguyên tạo hình đi ngang qua phía trước bánh sau ở `vis=1.0`, không có bất kỳ xe nào khác nhìn thấy được dù có tới 34 object `null` phía sau.
- Nhận xét nhãn: Gồm `bus #1` (`680×302 px`, `vis=0.978`) và `person #3` (`52×146 px`, `vis=1.0`); mask và box chính xác, sát vật thể; 34 object `null` bị thân xe buýt quá lớn che kín hoàn toàn.
- Cần cải thiện kịch bản: Đặt xe buýt hơi lệch sang một làn hoặc chéo góc để không che kín 100% các xe phía sau; cho người đi bộ bước ra từ sau xe buýt (những frame người bị che một phần) thay vì đứng ở mặt trước.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tuyến đường chạy dọc tường chắn bê tông bên phải (lặp cảnh với ảnh 02); đầu xe buýt đâm sát vào tường bê tông đến mức đèn pha rọi thành đốm sáng tròn gắt ngay trên mặt tường sát mũi xe, còn bánh sau hở nhẹ trên mặt đường. `person #3` đi ngang trước thân xe (`vis=1.0`), phía sau đuôi xe buýt có một phần đầu xe con (`car #17`) hắt sáng đèn pha và một vệt gầm xe (`car #2`).
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`533×216 px`, `vis=0.989`), `person #3` (`36×113 px`, `vis=1.0`), `car #17` (`23×29 px`, `vis=0.265`) và `car #2` (`80×6 px`, `vis=0.028`). Nhãn `car #2` chỉ là vệt mảnh cao 6 px dưới đuôi xe buýt — **cần lọc bỏ**; nhãn `car #17` diện tích 667 px² và thấy rõ góc đầu xe cùng đèn pha nên **nên giữ** làm ca xe bị che khuất 73%; 24 object `null`.
- Cần cải thiện kịch bản: Cấm đặt xe buýt đâm trực diện sát tường chắn; bổ sung bộ lọc hậu kỳ loại bỏ các box chiều cao ≤ 10 px hoặc `vis < 0.15`; thêm hạt mưa rơi thực tế.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Nền cảnh gần như trùng hoàn toàn với ảnh `1ec8b76a.png` (đoạn đường cong có tường bê tông phải và nhánh đường bên phải), chỉ khác vị trí xe buýt tiến ra giữa đường hơn và thiếu cái cây ở tiền cảnh trái. `person #3` đi ở trung tâm khung hình (`vis=1.0`), bánh sau xe buýt hơi hở trên mặt đường, bên phải có xe coupe đỏ đang rẽ/chạy ngược chiều, không thấy hạt mưa rơi.
- Nhận xét nhãn: Gồm 3 nhãn chuẩn xác: `bus #1` (`615×263 px`, `vis=0.987`), `person #3` (`48×140 px`, `vis=1.0`) và `car #14` (`181×59 px`, `vis=0.968`); mask và box đều khít, không bỏ sót vật thể nào; 30 object `null`.
- Cần cải thiện kịch bản: Giảm trùng lặp vị trí đặt camera trên cùng đoạn đường của Town03; tăng độ bám đất cho bánh xe buýt, thêm người đi bộ thứ hai đang ló ra sau xe buýt và bật hạt mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại lặp lại đúng hành lang tường chắn bê tông bên phải như `097fbf54.png` và `659549ba.png`. Đuôi xe buýt đè lên mép vỉa hè trái (bánh sau bị mặt vỉa hè cắt nhẹ phần đáy), mũi xe nằm sát tường phải; `person #3` đứng sát đầu xe buýt bên phải (`vis=1.0`); không có xe con nào nhìn thấy dù có tới 41 object `null` ẩn phía sau.
- Nhận xét nhãn: Có `bus #1` (`564×230 px`, `vis=0.981`) và `person #3` (`38×122 px`, `vis=1.0`) bám sát phần nhìn thấy; không có nhãn lỗi hay bỏ sót vật thể hiển thị.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí lấy mẫu trên bản đồ (tránh lặp đi lặp lại cùng đoạn tường chắn); thêm ràng buộc không cho xe buýt đè lên gờ vỉa hè và giảm bớt spawn ẩn phía sau để đưa xe con vào vùng nhìn thấy của camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường dân cư có ghế băng công viên bên phải và nhà mái ngói bên trái; mặt đường hơi ẩm nhưng không có hạt mưa. Bánh trước xe buýt đè sát mép vỉa hè phải; ngoài `person #3` đang bước trước bánh trước xe buýt, có thêm một người đi bộ nữ (`person #7`) mặc áo xanh đứng yên trên vỉa hè bên phải. Đây là một trong hai frame hiếm hoi trong lô có nhiều hơn 1 người nhìn thấy được.
- Nhận xét nhãn: Gồm `bus #1` (`629×271 px`, `vis=0.978`), `person #3` (`48×145 px`, `vis=0.999`) và `person #7` (`53×187 px`, `vis=1.0`); các box đều khít sát người và xe (chỉ có gương xe buýt chạm nhẹ mép trái box `person #7`); 4 object `null`.
- Cần cải thiện kịch bản: Nên cho người đi bộ phụ như `person #7` tham gia băng qua đường hoặc bị xe buýt che một nửa thay vì đứng bất động trên vỉa hè; giữ bánh trước xe buýt không leo lề và thêm xe cộ trên đường.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng có tường gạch thấp hai bên và bóng cầu vượt thép ở hậu cảnh xa bên trái; mặt đường lộ rõ các mảng vuông ghép shading/reflection kém tự nhiên, không thấy hạt mưa. Xe buýt đặt hơi chếch sang phải, `person #3` đi ngang trước bánh sau (`vis=1.0`), hoàn toàn không có xe con nào hiển thị (chỉ có 1 object `null`).
- Nhận xét nhãn: Gồm `bus #1` (`656×298 px`, `vis=0.984`) và `person #3` (`53×148 px`, `vis=1.0`) rất sát vật thể, không sót nhãn và không có nhãn nhiễu.
- Cần cải thiện kịch bản: Tăng mật độ xe con lưu thông thực sự trong tầm nhìn camera (hiện tổng mật độ gần như bằng 0 ngoài xe buýt); chỉnh vật liệu mặt đường hoặc bật mưa rơi để giảm cảm giác giả từ các ô lưới phản chiếu.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường khu dân cư có hàng rào gỗ trắng và hàng cây bên phải; mặt đường phản chiếu ẩm vừa, không có mưa rơi. Xe buýt đặt khá gần camera (`726×292 px`) chắn hết cả hai làn đường, phần đuôi hơi chồm qua mép vỉa hè trái; `person #3` bước trước giữa xe ở trạng thái lộ hoàn toàn; không thấy xe nào khác trong khung hình dù có 26 object `null`.
- Nhận xét nhãn: Có `bus #1` (`726×292 px`, `vis=0.986`) và `person #3` (`52×163 px`, `vis=1.0`) khớp sát mask; gương chiếu hậu phải kéo rộng mép phải box xe buýt ra khoảng 40 px phần nền trống; không thiếu nhãn.
- Cần cải thiện kịch bản: Đưa xe buýt ra xa thêm hoặc xoay chéo góc để bớt che kín cả khung hình; thêm người đi bộ đang ló ra từ phía sau đuôi xe buýt và xe cộ ở làn đối diện.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng thoáng có đèn tín hiệu giao thông (đỏ ở hai chiều) và dãy nhà gạch; ánh sáng chập tối và độ ẩm mặt đường khá hợp lý nhưng thiếu hạt mưa rơi. Xe buýt đỗ ngang giữa vạch dừng giao lộ ở khoảng cách chuẩn (~12 m), `person #3` đứng nghiêng gần chính giữa xe (tư thế thẳng người hơn các frame khác); không có xe con nào xuất hiện dù bối cảnh ngã tư lớn rất trống trải.
- Nhận xét nhãn: Gồm `bus #1` (`582×237 px`, `vis=0.988`) và `person #3` (`27×126 px`, `vis=1.0`) bám sát thân người và xe; 4 object `null`; không lỗi mask/box.
- Cần cải thiện kịch bản: Bổ sung thêm các xe đang dừng chờ đèn đỏ tại ngã tư rộng này để cảnh thật hơn và đạt mục tiêu mật độ S-01; cho người đi bộ di chuyển với dáng đi tự nhiên hơn và có ca bị che khuất một phần.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường dưới gầm cầu vượt thép có dầm vàng và trụ bê tông lớn bên phải; trời tối, mặt đường có ô phản chiếu ẩm nhưng không thấy mưa rơi. Phần đầu xe buýt sát/cọ nhẹ vào trụ cầu bê tông bên phải và bánh sau hơi hở trên vạch kẻ vàng (thiếu bóng tiếp xúc); `person #3` đi ngang trước bánh trước, không có xe con nào khác hiển thị.
- Nhận xét nhãn: Gồm `bus #1` (`594×258 px`, `vis=0.986`) và `person #3` (`41×128 px`, `vis=1.0`); box chuẩn và sát vật thể, có 14 object `null` không nhìn thấy; không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách an toàn giữa xe buýt với các trụ cầu vượt để tránh cảnh xe chèn sát trụ bê tông; hiệu chỉnh tiếp xúc bánh xe với mặt đường và thêm xe lưu thông phía làn dưới cầu vượt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư gần cầu vượt thép phía sau; có xe sedan xanh đen (`car #4`) bật đèn pha đang tiến ra từ phía sau đuôi xe buýt — đúng tinh thần tình huống phức tạp nhiều phương tiện bị che khuất một phần. Tuy nhiên `person #3` vẫn đi phía trước lộ hoàn toàn ở mép đuôi xe buýt, trời không thấy hạt mưa rơi.
- Nhận xét nhãn: Gồm 4 nhãn: `bus #1` (`687×271 px`, `vis=0.985`), `person #3` (`54×154 px`, `vis=1.0`), `car #4` (`129×77 px`, `vis=0.58`) và `car #2` (`6×2 px`, `vis=0.001`). Nhãn `car #4` rất tốt (bị che 42%, box chuẩn), nhưng `car #2` chỉ là **12 pixel** (`6×2 px`, che 99,9%) sát ống quần `person #3` — hoàn toàn không thể nhận biết, **bắt buộc phải lọc bỏ**; có 1 object `null`.
- Cần cải thiện kịch bản: Áp dụng ngay ngưỡng lọc `min_area_px2 >= 400` và `min_visible >= 0.15` để loại các nhãn nhiễu như `car #2`; dịch chuyển người đi bộ sang vùng che khuất phía sau/mũi xe buýt tương tự cách `car #4` bị che.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh bên trong đường hầm tường gạch trắng (tương tự `40394169.png`), trụ bê tông lớn bên trái che khuất khoảng 14% phần đuôi xe buýt (`vis=0.862`), tạo được hiệu ứng che khuất vật cản lớn khá thực tế. Tuy vậy môi trường trong hầm kín mất hoàn toàn đặc trưng mưa/sương/chập tối của S-01 và mặt đường sáng bóng do đèn trần hầm; `person #3` đi trước bánh trước, không có xe nào khác hiển thị.
- Nhận xét nhãn: Gồm `bus #1` (`552×249 px`, `vis=0.862`) và `person #3` (`44×137 px`, `vis=1.0`); mask và box của `bus #1` cắt theo đúng rìa cột bê tông bên trái rất chuẩn; có 19 object `null` ẩn phía sau; không sót nhãn.
- Cần cải thiện kịch bản: Nếu muốn giữ hầm chui làm ca che khuất bởi trụ cột, cần đặt thêm người đi bộ ló ra sau chính trụ cột đó; nếu muốn đúng kịch bản thời tiết S-01, nên chuyển ra ngoài trời và giảm mật độ spawn ở hầm kín.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường sát cầu vượt thép bên trái và tòa nhà gạch bên phải (gần giống bối cảnh `a126bc19.png`). Bánh trước xe buýt chạm nhẹ lên mép vỉa hè bên phải, mặt đường phản chiếu nhẹ nhưng thiếu hạt mưa rơi; `person #3` đi ngang trước giữa thân xe ở `vis=1.0`, không có xe con nào xuất hiện trong khung hình.
- Nhận xét nhãn: Gồm `bus #1` (`683×282 px`, `vis=0.984`) và `person #3` (`49×153 px`, `vis=1.0`), cả hai đều bám sát mask; có 1 object `null`; không bỏ sót vật thể nhìn thấy.
- Cần cải thiện kịch bản: Tránh để đầu xe buýt chồm lên vỉa hè phải; bổ sung xe con chạy làn bên trái dưới cầu vượt và đa dạng hóa người đi bộ (thêm người bị che một phần phía sau xe).

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nghiêm trọng nhất trong lô: bên trong đường hầm cong, thân xe buýt **đâm xuyên thẳng qua cột bê tông lớn** giữa đường (`bus #1 vis=0.66`), làm cả nửa sau xe biến mất sau/trong khối trụ hầm; đồng thời `person #3` đứng sát rìa tối của trụ bê tông nên độ tương phản rất thấp, khó nhìn trong ảnh RGB, và hoàn toàn mất bối cảnh mưa/chập tối ngoài trời.
- Nhận xét nhãn: Gồm `bus #1` (`628×274 px`, `vis=0.66`) và `person #3` (`53×150 px`, `vis=1.0`). Vì cột hầm chia đôi thân xe buýt, box `bus #1` buộc phải kéo dài qua cả phần cột bê tông rộng lớn ở giữa, gây nhiễu nặng nếu dùng để huấn luyện detector mà không tách/lọc ca clipping; có 1 object `null`.
- Cần cải thiện kịch bản: **Bắt buộc kiểm tra va chạm 3D (`bounding-box overlap / collision check`)** trước khi đặt xe buýt và người đi bộ để loại bỏ hoàn toàn lỗi xuyên cột/tường như frame này; đồng thời loại khu vực đường hầm khỏi kịch bản mưa ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có vạch kẻ người đi bộ (`crosswalk`) khá rõ vào buổi tối, trời tối hơn nhiều frame khác và thấy rõ đèn pha xe con đỏ (`car #6`) đang đi ngang phía sau mũi xe buýt; `person #3` đi đúng trên vạch qua đường nhưng bị chìm màu vào nền tối thân dưới xe buýt; không thấy hạt mưa rơi rõ rệt.
- Nhận xét nhãn: Có 4 nhãn: `bus #1` (`547×248 px`, `vis=0.987`), `person #3` (`33×117 px`, `vis=1.0`), `car #6` (`57×36 px`, `vis=0.457`) và `car #2` (`3×3 px`, `vis=0.002`). Nhãn `car #6` là ca che khuất khá hay (`45,7%`), nhưng `car #2` chỉ là **9 pixel** (`3×3 px`) ở rìa bánh sau xe buýt — hoàn toàn là rác nhãn và **phải lọc bỏ**; có 13 object `null`.
- Cần cải thiện kịch bản: Bật lọc `min_area_px2 >= 400` và `min_visible >= 0.15` để tự động loại bỏ các chấm `3×3 px` như `car #2`; bổ sung đèn đường/đèn pha xe mình chiếu sáng nhẹ người đi bộ trên vạch qua đường và thêm hạt mưa rơi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường sát cầu vượt thép bên trái (rất giống `a126bc19.png` và `b5167bd2.png`), mặt đường có các mảng bóng vuông lặp và thiếu hạt mưa rơi. Đầu xe buýt chồm lên vỉa hè phải và bánh sau hơi hở khỏi vạch vàng; `person #3` bước trước giữa thân xe (`vis=1.0`); phía xa tít dưới gầm cầu vượt bên trái có một chấm sáng nhỏ của xe `car #4`.
- Nhận xét nhãn: Gồm `bus #1` (`654×279 px`, `vis=0.987`), `person #3` (`48×146 px`, `vis=1.0`) và `car #4` (`9×4 px`, `vis=1.0`). Tuy `car #4` không bị che (`vis=1.0`), kích thước chỉ **9×4 px (36 px²)** quá xa và quá nhỏ dưới chuẩn nhận diện tối thiểu (~20×20 px) nên **cần lọc bỏ** theo ngưỡng diện tích; có 4 object `null`.
- Cần cải thiện kịch bản: Áp dụng ngưỡng diện tích tối thiểu (`min_area_px2 >= 400`) ngay cả khi `visibility = 1.0`; tránh đặt xe buýt leo mép vỉa hè và đưa xe con lại gần hơn trong vùng 15–35 m.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bức tường/trụ bê tông lớn màu tối chiếm toàn bộ 1/3 khung hình bên trái che khuất khoảng 20% đuôi xe buýt, còn đầu xe bên phải nằm sát tường chắn khiến đèn pha dội sáng vào tường. Đặc biệt `person #3` đứng ngay góc tối sát trụ và bánh sau xe buýt nên rất khó quan sát bằng mắt thường trong ảnh gốc; không thấy mưa rơi.
- Nhận xét nhãn: Gồm `bus #1` (`492×243 px`, `vis=0.797`) và `person #3` (`29×131 px`, `vis=1.0`); mask của `bus #1` bám sát mép tường che khuất rất chuẩn, còn `person #3` vẫn ôm sát người dù vùng ảnh rất tối; có 12 object `null`.
- Cần cải thiện kịch bản: Đây là ca ánh sáng yếu + vật cản lớn khá tốt cho góc khuất, nhưng cần đặt người đi bộ ló ra một phần từ chính mép trụ/đuôi xe thay vì đứng trọn ở vùng rìa tối, đồng thời tránh dí mũi xe buýt sát tường bên phải.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ngã tư đô thị cạnh tòa nhà văn phòng cong nhiều cửa kính; ánh sáng chập tối và độ phản chiếu mặt đường khá hợp lý nhưng thiếu hạt mưa rơi. Bánh sau xe buýt hơi hở nhẹ khỏi mặt đường; ngoài `person #3` đi ngang sát đầu xe buýt (`vis=1.0`), bên vỉa hè phải có thêm một người đi bộ nam mặc áo kẻ ca-rô (`person #29`) đứng quay mặt về phía tường; không có xe con nào hiển thị dù có tới 35 object `null`.
- Nhận xét nhãn: Gồm 3 nhãn: `bus #1` (`670×274 px`, `vis=0.98`), `person #3` (`53×152 px`, `vis=1.0`) và `person #29` (`40×92 px`, `vis=0.999`); các mask và box đều khít chính xác, không bỏ sót vật thể nhìn thấy.
- Cần cải thiện kịch bản: Cho người đi bộ thứ hai (`person #29`) di chuyển về phía lòng đường hoặc xuất hiện từ sau xe buýt thay vì đứng quay lưng vào tường; giữ bánh sau tiếp đất tốt hơn và tăng xe cộ hiển thị ở giao lộ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn tín hiệu trắng dựng sát mép phải, bầu trời tối phía trên bên trái có thể thấy vài vệt mưa mờ nhưng tổng thể vẫn rất nhạt so với `Mưa 42`. Đầu xe buýt đặt sát cột đèn giao thông (gương chiếu hậu vươn gần chạm cột) và bánh trước sát gờ vỉa hè; `person #3` bước trước bánh sau (`vis=1.0`); không có xe con nào nhìn thấy (10 object `null`).
- Nhận xét nhãn: Gồm `bus #1` (`598×245 px`, `vis=0.982`) và `person #3` (`40×131 px`, `vis=1.0`) bám sát biên pixel, không bị lẫn cột đèn vào mask xe buýt, không sót nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa mũi xe buýt với cột đèn giao thông, tăng cường độ hiệu ứng hạt mưa và thêm xe dừng/chạy ở làn cắt ngang để khớp kịch bản S-01.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng đoạn đường dọc tường chắn bê tông phải (tương tự `097fbf54.png`, `659549ba.png`, `72f550e0.png`); mũi xe buýt ép sát tường làm đèn pha rọi mảng sáng tròn gắt trên tường bê tông và bánh sau hở nhẹ trên mặt đường. `person #3` bước gần bánh trước (`vis=1.0`), dưới cản sau xe buýt lộ nhẹ phần bánh/gầm và ánh đèn hậu đỏ của xe con `car #2`, ngoài ra có 34 object `null` ẩn phía sau.
- Nhận xét nhãn: Gồm `bus #1` (`539×226 px`, `vis=0.985`), `person #3` (`38×117 px`, `vis=1.0`) và `car #2` (`81×11 px`, `vis=0.094`). Mặc dù diện tích box `car #2` là 891 px², tỷ lệ nhìn thấy chỉ 9,4% (`vis=0.094`) và chỉ lộ dải gầm cao 11 px dưới đuôi xe buýt nên **nên lọc bỏ** để tránh gây nhiễu khi huấn luyện nhận diện ô tô.
- Cần cải thiện kịch bản: Loại bỏ vị trí đặt xe buýt đâm sát tường bê tông; áp dụng bộ lọc `min_visible >= 0.15` kết hợp `min_height >= 15 px` cho nhãn xe bị che dưới gầm; tăng xe xuất hiện rõ ràng ở làn đường phía trước/bên cạnh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. **Thiếu đa dạng nhân vật & sai lệch vị trí che khuất người đi bộ (30/30 ảnh):** Toàn bộ 30 ảnh đều lặp lại đúng một mẫu nhân vật `person #3` (bộ đồ vàng-nâu, `visibility >= 0.999` ở **30/30 ảnh**) đứng lộ hoàn toàn ở phía trước thân xe buýt thay vì tình huống nguy hiểm là người bất ngờ bước ra từ phía sau hoặc mép khuất của xe buýt; chỉ có 2/30 ảnh (`8a6f0943.png`, `e04b23dc.png`) có thêm một người đi bộ khác đứng trên vỉa hè.
  2. **Lỗi vật lý đặt xe buýt & lặp bối cảnh (clipping, leo lề, lơ lửng, kẹt trong hầm):** Xe buýt bị đặt xuyên thân cây (`097fbf54.png`), xuyên trụ bê tông trong hầm (`ba18d40f.png`, `vis=0.66`), ép mũi sát tường bê tông (`659549ba.png`, `72f550e0.png`, `f49a4e3a.png`), trèo bánh lên vỉa hè/bãi cỏ (`1ec8b76a.png`, `2b359456.png`, `4cdef839.png`, `506e3c94.png`, `5b7d2bfe.png`, `d5f2d73a.png`) hoặc lơ lửng nhẹ bánh xe (`0043cbf5.png`, `6b3f55f3.png`, `e04b23dc.png`); đồng thời 3/30 ảnh rơi vào trong hầm kín (`40394169.png`, `aa16401a.png`, `ba18d40f.png`) làm mất hoàn toàn hiệu ứng trời tối/mưa và nhiều frame lặp lại cùng đoạn tường chắn hoặc gầm cầu vượt của `Town03`.
  3. **Mật độ xe hiển thị thực tế rất thấp kèm nhiều nhãn `car` rác siêu nhỏ/bị che gần hết:** Dù `objects.json` ghi nhận tới 457 object `null` (`308 car`, `149 person`), có tới **20/30 ảnh hoàn toàn không thấy chiếc xe nào khác** ngoài xe buýt; trong 14 nhãn `car` nhìn thấy ở 10 ảnh còn lại thì có tới **7/14 nhãn (50%)** là mảnh cực nhỏ hoặc bị che >90% dưới gầm xe buýt (`a3cc7d29.png` 6×2 px `vis=0.001`, `cac46a37.png` 3×3 px `vis=0.002`, `d5f2d73a.png` 9×4 px, `2b359456.png` 77×5 px `vis=0.012`, `659549ba.png` 80×6 px `vis=0.028`, `40394169.png` 38×9 px `vis=0.031`, `f49a4e3a.png` 81×11 px `vis=0.094`). Bên cạnh đó, **hạt mưa rơi hầu như không thấy** dù cấu hình `Mưa 42`.
- Tình huống còn thiếu: 
  - Người đi bộ (đặc biệt là **trẻ em**) bất ngờ ló ra từ sau hoặc mép đầu xe buýt với mức độ che khuất bán phần thực tế (`visibility` trong khoảng `0.25–0.75`), cũng như người mặc áo mưa, cầm ô hoặc trang phục tối màu vào ban đêm.
  - Bối cảnh giao thông Việt Nam và các điều kiện tầm nhìn khắc nghiệt: **người điều khiển xe hai bánh (xe máy/xe đạp)**, ngõ hẹp nhiều xe đỗ hai bên, giờ tan tầm đông đúc nhiều lớp phương tiện đan xen, mưa lớn có vệt mưa/nhòe kính lái kết hợp phản chiếu đèn pha ngược sáng, và sương mù dày (`fog > 60`).
- Đề xuất kịch bản cho lần chạy sau: 
  - **Môi trường & thời tiết:** Không chỉ dùng `Town03` (tránh các hầm kín khi kiểm thử thời tiết); thử thêm bản đồ có phố hẹp/ngã tư đô thị (như `Town10HD` hoặc đường phố hẹp hơn), tăng `weather.rain` lên `70–85` kèm hạt mưa/giọt nước kính lái (`puddles` vừa phải để tránh lưới vuông mặt đường), thêm các biến thể `weather.fog` (`50–80`) và góc mặt trời thấp ngược sáng (`sun_altitude_deg` từ `-12°` đến `+8°`), bật đèn pha xe ego và đèn đường tự nhiên hơn.
  - **Đặt xe buýt & kiểm tra va chạm:** Bắt buộc kiểm tra `collision / clearance` với vỉa hè, cây, cột, tường chắn và chạy `ground snap` cho cả 4 bánh; đa dạng hóa góc xoay xe buýt (`60°–110°` hoặc xe buýt đỗ sát lề đường cùng chiều) và khoảng cách camera (`8–18 m`) thay vì luôn chắn ngang 90° giữa đường.
  - **Đa dạng hóa người đi bộ & xe cộ:** Ngẫu nhiên nhiều blueprint người đi bộ (cả trẻ em, người lớn mặc áo tối/sáng), đặt quỹ đạo người đi bộ đi từ phía sau/mũi xe buýt băng ra đường để thu được chuỗi frame có `visibility` tăng dần (`0.2 → 0.5 → 0.9`); ép ít nhất 2–5 xe con nằm trong vùng nhìn trực tiếp (10–35 m) trước khi chụp thay vì bị thân xe buýt che sạch thành `null`.
  - **Lọc hậu kỳ chất lượng nhãn:** Áp dụng bộ lọc tự động trước khi xuất tập huấn luyện cuối với `min_area_px2 >= 400` (và cạnh nhỏ nhất ≥ `14 px`) cùng `min_visible >= 0.15` (riêng `person` có thể giữ từ `0.20`) để loại bỏ toàn bộ vệt gầm xe và điểm ảnh rác; đồng thời gắn cờ kiểm duyệt (`overlap_review`) cho các ca xuyên vật cản.
