---
name: react-performance
description: Sử dụng skill này khi tối ưu hiệu năng, xử lý re-render thừa, lazy load, code splitting, hoặc tối ưu danh sách dài. Kích hoạt khi user nói "performance", "tối ưu", "re-render", "lazy load", "chậm", "memo".
---

# React Performance

## Nguyên tắc chung — chỉ tối ưu khi có bằng chứng

- Không thêm `memo`/`useMemo`/`useCallback` tràn lan "phòng khi cần" — chỉ tối ưu khi đã xác định
  đúng chỗ gây re-render thừa hoặc tính toán nặng lặp lại (dùng React DevTools Profiler kiểm tra).

## Kỹ thuật ưu tiên

- **Code splitting theo route**: dùng `React.lazy` + `Suspense` cho từng page/route, không bundle
  toàn bộ app vào 1 chunk.
- **Danh sách dài** (>100 item): dùng virtualization (`@tanstack/react-virtual`) thay vì render
  toàn bộ DOM node.
- **Debounce/throttle** cho input tìm kiếm gọi API (search-as-you-type), tránh gọi API mỗi
  keystroke.
- **Ảnh**: dùng `loading="lazy"`, định dạng tối ưu (WebP/AVIF khi có thể), đặt kích thước cố định
  (`width`/`height`) tránh layout shift.
- **React Query**: tận dụng cache/staleTime hợp lý để tránh gọi lại API không cần thiết khi
  chuyển qua lại giữa các tab/route.

## Tránh các lỗi phổ biến

- Không tạo object/array/function mới trong JSX render mỗi lần (`onClick={() => ...}` với logic
  phức tạp lặp lại) nếu component con có `memo` và điều này gây re-render — đưa ra ngoài bằng
  `useCallback` khi thật sự cần.
- Không đặt state cập nhật liên tục (VD: vị trí chuột, scroll) ở component cha cao, khiến toàn bộ
  cây con re-render — cô lập state đó vào component nhỏ nhất chứa nó.
- Không import toàn bộ thư viện lớn (`import _ from 'lodash'`) khi chỉ cần 1 hàm — import theo
  path cụ thể (`import debounce from 'lodash/debounce'`) để giảm bundle size.

## Checklist khi review performance

- [ ] Đã đo bằng Profiler trước khi tối ưu, không tối ưu theo cảm tính?
- [ ] Route lớn có code-splitting chưa?
- [ ] List dài có virtualization chưa?
- [ ] Bundle size có bị phình do import sai cách không?
