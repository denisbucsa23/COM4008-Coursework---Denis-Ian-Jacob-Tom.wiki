![image](https://github.com/user-attachments/assets/a3e842f2-5878-4cc7-a2da-3a145a7642d2)

Here we use the code Nick helped us to make a bullet class in order to fire them at the invaders and make them 'disappear' off the screen.

# Bullet class
class Bullet:
    def __init__(self, x, y, w, h, s):
        self.x = x
        self.y = y
        self.width = w
        self.height = h
        self.speed = s
        self.rect = pygame.Rect(self.x, self.y, self.width, self.height)

    def update(self):
        self.rect = pygame.Rect(self.x, self.y, self.width, self.height) 