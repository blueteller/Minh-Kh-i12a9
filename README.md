# Minh-Kh-i12a9
Vẽ hình tròn hoàn hảo 
def midpoint_circle(radius):
    x = 0
    y = radius
    d = 1 - radius
    points = []
    while x <= y:
        points += [( x,  y), ( y,  x), (-x,  y), (-y,  x),
                   (-x, -y), (-y, -x), ( x, -y), ( y, -x)]
        if d < 0:
            d += 2*x + 3
        else:
            d += 2*(x - y) + 5
            y -= 1
        x += 1
    # loại trùng lặp nếu cần, chuyển sang tâm tùy ý
    return points

# ví dụ dùng: in từng pixel hoặc vẽ trên canvas
pts = midpoint_circle(50)
