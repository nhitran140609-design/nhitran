/* ========================================================
   FILE: engine.js
   BỘ NÃO LOGIC CHÍNH: ĐẠI VIỆT - HUYỀN THOẠI LAM SƠN
======================================================== */

// --- 1. DỮ LIỆU ĐỦ 22 MÀN CHƠI CHIẾN DỊCH ---
const CAMPAIGN_DATA = [
    { id: 1, pos: [35, 45], title: "1. Khởi nghĩa ở Lam Sơn", desc: "Năm 1418, Lê Lợi phất cờ khởi nghĩa, tụ tập anh hào tại Lũng Nhai. Nhiệm vụ: Xây dựng căn cứ, thu thập rèn đúc vũ khí." },
    { id: 2, pos: [30, 42], title: "2. Về Chí Linh lần thứ nhất", desc: "Thế giặc mạnh, nghĩa quân rút lên núi Chí Linh bảo toàn lực lượng. Nhiệm vụ: Phòng thủ tháp, vác đá, cắm chông chặn địch." },
    { id: 3, pos: [28, 40], title: "3. Về Chí Linh lần thứ hai", desc: "Tuyệt lương. Lê Lai đổi áo bào đóng giả Lê Lợi để giải vây. Nhiệm vụ: Điều khiển Lê Lai mở đường máu, thu hút hỏa lực." },
    { id: 4, pos: [25, 45], title: "4. Lư Sơn củng cố", desc: "Bình Định Vương chuyển quân đến Lư Sơn dưỡng sức. Nhiệm vụ: Quản lý tài nguyên, cử trinh sát thu thập lương thảo thuốc men." },
    { id: 5, pos: [22, 48], title: "5. Đóng quân Lỗi Giang", desc: "Di chuyển căn cứ linh hoạt tránh truy quét. Nhiệm vụ: Hộ tống dân binh già yếu, trâu bò vượt sông Mã." },
    { id: 6, pos: [20, 50], title: "6. Nguyễn Trãi dâng sách", desc: "Nguyễn Trãi dâng Bình Ngô Sách. Nhiệm vụ: Mở khóa Cây Kỹ Năng Chiến Thuật, thả diều truyền tin tâm lý chiến." },
    { id: 7, pos: [18, 52], title: "7. Phá quân Trần Trí", desc: "Áp dụng kế sách mới phục kích tướng Minh. Nhiệm vụ: Lén lút (Stealth), chờ giặc vào lùm cây kích hoạt ám hiệu tấn công." },
    { id: 8, pos: [28, 38], title: "8. Chí Linh lần thứ ba", desc: "Quân Minh điên cuồng báo thù. Nhiệm vụ: Sinh tồn khắc nghiệt. Thanh thể lực giảm nhanh, lẩn tránh chó săn giặc." },
    { id: 9, pos: [25, 55], title: "9. Hết lương xin hòa", desc: "Lê Lợi đút lót vàng bạc cầu hòa để hoãn binh. Nhiệm vụ: Đàm phán tâm lý chiến, ngầm rèn vũ khí dưới hầm." },
    { id: 10, pos: [50, 50], title: "10. Lấy đất Nghệ An", desc: "Bất ngờ Nam tiến theo kế Nguyễn Chích. Nhiệm vụ: Đánh chiếm Trà Long, điều khiển voi chiến húc đổ cổng thành." },
    { id: 11, pos: [45, 55], title: "11. Vây thành Tây Đô", desc: "Quay lại giải phóng Thanh Hóa. Nhiệm vụ: Chế tạo máy bắn đá, đắp đập cắt đứt nguồn nước của địch." },
    { id: 12, pos: [65, 55], title: "12. Lấy Tân Bình - Thuận Hóa", desc: "Trần Nguyên Hãn dẹp quân Minh phía Nam. Nhiệm vụ: Thủy chiến, bắn hỏa tiễn, nhảy sang thuyền địch cận chiến." },
    { id: 13, pos: [20, 55], title: "13. Tiến ra Đông Đô", desc: "Chia 3 đạo quân Bắc tiến. Nhiệm vụ: Điều binh trên sa bàn chiến lược vĩ mô, cắt đứt đường tiếp viện giặc." },
    { id: 14, pos: [15, 60], title: "14. Trận Tốt Động - Chúc Động", desc: "Phục kích 10 vạn quân Vương Thông. Nhiệm vụ: Nấp dưới bùn lau sậy, đợi trời mưa kích hoạt pháo hiệu đánh úp." },
    { id: 15, pos: [12, 62], title: "15. Vây thành Đông Đô", desc: "Xiết chặt vòng vây Hà Nội. Nhiệm vụ: Tâm lý chiến, bắn tên buộc thư dụ hàng vào thành làm giảm sĩ khí." },
    { id: 16, pos: [10, 65], title: "16. Vương Thông lừa hòa", desc: "Giặc xin hòa nhưng ngầm đào hào chờ viện binh. Nhiệm vụ: Đột nhập doanh trại đêm đánh cắp mật thư." },
    { id: 17, pos: [11, 60], title: "17. Lầu Bồ Đề chỉ huy", desc: "Lê Lợi dựng lầu cao ven sông Hồng quan sát. Nhiệm vụ: Bắn tỉa nỏ liên châu hạ gục thích khách bơi qua sông." },
    { id: 18, pos: [14, 58], title: "18. Trị quân dân", desc: "Thiết lập pháp luật nghiêm minh. Nhiệm vụ: Xử án, trừng phạt lính cướp bóc để thu phục 100% Lòng Dân." },
    { id: 19, pos: [8, 65], title: "19. Trận Chi Lăng", desc: "10 vạn viện binh Liễu Thăng kéo sang. Nhiệm vụ: Rượt đuổi tốc độ trên ngựa, thả đá lăn, quyết đấu trảm Liễu Thăng." },
    { id: 20, pos: [12, 63], title: "20. Vương Thông xin hòa", desc: "Hội thề Đông Quan. Nhiệm vụ: Điều phối lễ vật bồi thường, cấp thuyền ngựa cho hàng binh rút về nước." },
    { id: 21, pos: [10, 60], title: "21. Trần Cao dâng biểu", desc: "Ngoại giao mềm dẻo xin phong. Nhiệm vụ: Viết thư ngoại giao khéo léo để xoa dịu hoàng đế triều Minh." },
    { id: 22, pos: [18, 60], title: "22. Bình Ngô Đại Cáo", desc: "Kết thúc chiến tranh, Lê Lợi lên ngôi. Nhiệm vụ: Cinematic. Lê Lợi bước lên điện Kính Thiên, Nguyễn Trãi đọc cáo trạng." }
];

// --- 2. DỮ LIỆU BÁCH KHOA KHÍ TÀI (CODEX) ---
const CODEX_DATA = {
    'sword': { icon: '🗡️', name: 'Gươm Thuận Thiên (Đoản Đao)', desc: '<b>Phân loại:</b> Vũ khí cận chiến phe Lam Sơn.<br><br><b>Thực chiến:</b> Vũ khí tối thượng cho lối đánh "đoản binh phá trường trận". Nghĩa quân dùng luồn lách dưới bụng ngựa, cắt gân kỵ binh Minh, phá vỡ đội hình giáo dài.' },
    'elephant': { icon: '🐘', name: 'Voi Chiến Đại Việt', desc: '<b>Phân loại:</b> Khí tài hạng nặng / Xuyên phá.<br><br><b>Thực chiến:</b> Đóng vai trò "xe tăng" thời trung cổ. Bọc giáp da trâu, cõng lầu cung thủ. Dùng để húc văng hàng rào phòng thủ và dẫm đạp phá vỡ đội hình bộ binh.' },
    'cannon': { icon: '🧨', name: 'Súng Thần Cơ Nhà Minh', desc: '<b>Phân loại:</b> Hỏa khí tầm xa phe Địch.<br><br><b>Thực chiến:</b> Ống đồng đúc nguyên khối, sát thương diện rộng. <b>Điểm yếu cốt tử:</b> Tịt ngòi hoàn toàn khi gặp mưa lớn (như trận Tốt Động - Chúc Động).' },
    'horse': { icon: '🐎', name: 'Ngựa Cỏ Giao Chỉ', desc: '<b>Phân loại:</b> Thú cưỡi cơ động phe Lam Sơn.<br><br><b>Thực chiến:</b> Nhỏ nhắn nhưng dai sức, leo núi và luồn lách khe hẹp cực tốt. Dùng trong chiến thuật rượt đuổi, giả thua để kéo giãn đội hình giặc ở Ải Chi Lăng.' },
    'trap': { icon: '🪨', name: 'Bẫy Đá & Chông Tre', desc: '<b>Phân loại:</b> Bẫy môi trường.<br><br><b>Thực chiến:</b> Lợi dụng địa hình hiểm trở vách đá tai mèo. Lăn đá từ trên cao xuống nghiền nát kỵ binh giặc lọt vào ổ phục kích.' }
};

// --- 3. QUẢN LÝ GIAO DIỆN & LOGIC ---
const GameEngine = {
    // Chuyển đổi giữa các màn hình
    showScreen: function(screenId) {
        document.querySelectorAll('.screen').forEach(scr => scr.classList.remove('active', 'hidden'));
        document.querySelectorAll('.screen').forEach(scr => scr.classList.add('hidden'));
        document.getElementById(screenId).classList.remove('hidden');
        document.getElementById(screenId).classList.add('active');
    },

    // Khởi tạo Bản Đồ
    initMap: function() {
        const container = document.getElementById('campaign-nodes-container');
        if(!container) return;
        
        CAMPAIGN_DATA.forEach(mission => {
            let node = document.createElement('div');
            node.className = 'map-node';
            // Vị trí (Tọa độ giả lập để rải đều trên màn hình)
            node.style.top = mission.pos[0] + '%';
            node.style.left = mission.pos[1] + '%';
            
            let label = document.createElement('div');
            label.className = 'node-label';
            label.innerText = mission.title;
            
            node.appendChild(label);
            node.onclick = () => this.openBriefing(mission.id);
            container.appendChild(node);
        });
    },

    // Mở hộp thoại tóm tắt trận đánh
    openBriefing: function(missionId) {
        const mission = CAMPAIGN_DATA.find(m => m.id === missionId);
        if(!mission) return;

        document.getElementById('briefing-title').innerText = mission.title;
        document.getElementById('briefing-desc').innerHTML = mission.desc;
        
        // Gán link chuyển file HTML thực tế của trận đánh đó (Vd: scenes/scene1.html)
        const btnEnter = document.getElementById('btn-enter-battle');
        btnEnter.onclick = () => {
            alert(`Sẽ chuyển hướng tải file HTML: scenes/scene${mission.id}.html`);
            // Lệnh thực tế sau này: window.location.href = `scenes/scene${mission.id}.html`;
        };

        document.getElementById('mission-briefing').classList.remove('hidden');
    },

    // Khởi tạo Bách Khoa Khí Tài
    initCodex: function() {
        const listContainer = document.getElementById('codex-list');
        if(!listContainer) return;

        // Tạo danh sách nút bấm
        for (let key in CODEX_DATA) {
            let item = document.createElement('div');
            item.className = 'codex-item';
            item.innerText = CODEX_DATA[key].name;
            item.onclick = () => {
                // Đổi class active
                document.querySelectorAll('.codex-item').forEach(i => i.classList.remove('active'));
                item.classList.add('active');
                this.loadCodexItem(key);
            };
            listContainer.appendChild(item);
        }
        
        // Load mặc định vũ khí đầu tiên
        this.loadCodexItem('sword');
        if(listContainer.firstChild) listContainer.firstChild.classList.add('active');
    },

    // Hiển thị chi tiết và mô hình xoay
    loadCodexItem: function(key) {
        const data = CODEX_DATA[key];
        document.getElementById('codex-model').innerText = data.icon; // Đổi Icon/Mô hình 3D
        document.getElementById('codex-title').innerText = data.name;
        document.getElementById('codex-desc').innerHTML = data.desc;
    }
};

// Khởi chạy hệ thống khi Load trang
window.onload = () => {
    GameEngine.initMap();
    GameEngine.initCodex();
};
