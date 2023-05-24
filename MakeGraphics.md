TỔNG HỢP HƯỚNG DẪN CODE ĐỒ HỌA
1. Tổng quan:
 - Hệ thống đồ họa sẽ cho ta thấy hình ảnh thông tin trò chơi ( các yếu tố mà người chơi có thể quan sát) tương ứng với mỗi state người chơi nhận được. Nó chỉ là phần hình ảnh và ta có thể đưa ra 1 hành động phù hợp để chuyển sang hình ảnh ứng với state tiếp theo.
 - Do đó, một ván chơi sẽ là một chuỗi những hình ảnh ứng với tất cả các state mà người chơi nhận được trong ván chơi đó.

2. Xây dựng các hàm:
1. get_state_image(state) -> Trả ra màn hình hình ảnh về bàn chơi dưới góc nhìn của người chơi, các thông tin này sẽ thể hiện từ state tương ứng.

2. get_description(action) -> Trả ra xâu string mô tả ý nghĩa của action tương ứng.
3. get_env_components(None) -> Trả ra một object chứa tất cả các thành phần của môi trường.
  + env
  + winner
  + list_other ...

4. get_main_player_state(env_components, list_agent, list_data, action):
    Mô tả input:
env_components: Các thành phần của môi trường
list_agent: Danh sách các agent trong hệ thống
list_data: Danh sách data của các agent trong hệ thống
    Mô tả output:
win: cho biết rằng người chơi chính đã chiến thắng hay chưa
state: trạng thái tiếp theo mà người chơi chính nhận được
new_env_components: các thành phần của môi trường sau khi xử lí




