---
name: react-styling
description: Sử dụng skill này khi viết CSS, dùng Tailwind, tổ chức style component, hoặc xây dựng design system/theme. Kích hoạt khi user nói "style", "css", "tailwind", "theme", "responsive", "design system".
---

# React Styling

## Nguyên tắc

- Ưu tiên **Tailwind CSS** utility-first cho phần lớn style; tránh viết CSS file riêng trừ khi có
  animation phức tạp hoặc style không biểu diễn được bằng utility class.
- Không dùng inline style (`style={{ ... }}`) trừ khi giá trị hoàn toàn động từ data (VD:
  `width` theo % tính toán runtime).
- Component UI dùng chung (`shared/components/`) phải nhận props để tùy biến (variant, size),
  không hardcode class cứng khiến không tái sử dụng được.

## Tổ chức design token

- Định nghĩa màu sắc, spacing, font-size tập trung trong `tailwind.config.ts` (theme.extend),
  không dùng giá trị hex/px rời rạc trực tiếp trong JSX.
- Đặt tên token theo ý nghĩa (semantic), không theo giá trị: `primary`, `danger`, `surface` thay
  vì `blue-500-custom`.

## Responsive & Accessibility

- Mobile-first: viết class mặc định cho mobile, thêm breakpoint (`md:`, `lg:`) để mở rộng desktop.
- Mọi phần tử tương tác (button, input, link) phải có trạng thái `focus-visible` rõ ràng.
- Ảnh có `alt`; icon-only button phải có `aria-label`.
- Không dùng màu sắc là cách duy nhất truyền đạt trạng thái (VD: lỗi cần có icon/text, không chỉ
  đổi màu đỏ).

## Component variant pattern

```tsx
// Button.tsx — dùng class-variance-authority (cva) hoặc tương tự để quản lý variant
const buttonVariants = cva('rounded-md font-medium transition-colors', {
  variants: {
    variant: {
      primary: 'bg-primary text-white hover:bg-primary/90',
      outline: 'border border-gray-300 text-gray-700 hover:bg-gray-50',
    },
    size: {
      sm: 'px-3 py-1.5 text-sm',
      md: 'px-4 py-2 text-base',
    },
  },
  defaultVariants: { variant: 'primary', size: 'md' },
});
```

## Checklist

- [ ] Style dùng Tailwind utility, tránh inline style không cần thiết?
- [ ] Component chung có prop variant/size thay vì hardcode?
- [ ] Đã responsive từ mobile lên desktop chưa?
- [ ] Phần tử tương tác có accessibility attribute (alt, aria-label, focus state)?
