# zytron-ffvn
#include <iostream>
#include <limits>
#include <cstdlib>
#include <ctime>

using namespace std;

// Hàm hiển thị menu chính
void hienThiMenu() {
    cout << "\n========== MENU GIẢI TRÍ ==========\n";
    cout << "1. Chơi đoán số may mắn\n";
    cout << "2. Xem thông tin hệ thống\n";
    cout << "3. Cài đặt (demo)\n";
    cout << "0. Thoát\n";
    cout << "===================================\n";
    cout << "Chọn chức năng: ";
}

// Chức năng 1: Trò chơi đoán số
void choiDoanSo() {
    srand(time(0));
    int soBiMat = rand() % 100 + 1; // Số từ 1 đến 100
    int doan;
    int soLan = 0;

    cout << "\n--- ĐOÁN SỐ MAY MẮN (1-100) ---\n";
    do {
        cout << "Nhập số bạn đoán: ";
        cin >> doan;
        soLan++;

        if (doan > soBiMat) {
            cout << "Số bạn đoán lớn hơn số bí mật!\n";
        } else if (doan < soBiMat) {
            cout << "Số bạn đoán nhỏ hơn số bí mật!\n";
        } else {
            cout << "🎉 Chính xác! Bạn đoán đúng sau " << soLan << " lần thử.\n";
        }
    } while (doan != soBiMat);
}

// Chức năng 2: Hiển thị thông tin giả lập
void xemThongTin() {
    cout << "\n--- THÔNG TIN HỆ THỐNG ---\n";
    cout << "Tên menu: Zytron Entertainment Menu\n";
    cout << "Phiên bản: 1.0\n";
    cout << "Trạng thái: Đang hoạt động\n";
    cout << "Ghi chú: Đây là menu demo, bạn có thể thêm chức năng tùy ý.\n";
}

// Chức năng 3: Cài đặt giả lập
void caiDat() {
    cout << "\n--- CÀI ĐẶT ---\n";
    cout << "1. Bật/Tắt âm thanh (demo)\n";
    cout << "2. Thay đổi ngôn ngữ (demo)\n";
    cout << "0. Quay lại\n";
    cout << "Chọn: ";
    int luaChon;
    cin >> luaChon;
    // Chỉ hiển thị thông báo, không xử lý thực tế
    if (luaChon == 0) return;
    cout << "Chức năng cài đặt đang được phát triển.\n";
}

int main() {
    int luaChon;

    do {
        hienThiMenu();
        cin >> luaChon;

        // Kiểm tra đầu vào hợp lệ
        if (cin.fail()) {
            cin.clear(); // Xóa trạng thái lỗi
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Vui lòng nhập số!\n";
            continue;
        }

        switch (luaChon) {
            case 1:
                choiDoanSo();
                break;
            case 2:
                xemThongTin();
                break;
            case 3:
                caiDat();
                break;
            case 0:
                cout << "Tạm biệt! Hẹn gặp lại.\n";
                break;
            default:
                cout << "Lựa chọn không hợp lệ. Vui lòng chọn lại.\n";
        }
    } while (luaChon != 0);

    return 0;
}
