# solar-system-Computer-graphic-
#include <GL/freeglut.h>
#include <cmath>
#include <string>
#include <vector>

// 2D Solar System Simulation — C++ with OpenGL/FreeGLUT
// Controls: Space = pause/resume, +/- = change speed, R = reset, Esc = quit.
constexpr float PI = 3.14159265358979323846f;
float speedFactor = 1.0f;
bool paused = false;
float simTime = 0.0f;

struct Planet {
    const char* name;
    float orbit, radius, angularSpeed;
    float r, g, b;
};
const std::vector<Planet> planets = {
    {"Mercury", 0.16f, 0.018f, 1.60f, 0.68f, 0.67f, 0.64f},
    {"Venus",   0.27f, 0.027f, 1.15f, 0.92f, 0.65f, 0.28f},
    {"Earth",   0.39f, 0.030f, 0.85f, 0.20f, 0.55f, 0.95f},
    {"Mars",    0.51f, 0.024f, 0.68f, 0.92f, 0.30f, 0.20f},
    {"Jupiter", 0.69f, 0.055f, 0.38f, 0.85f, 0.62f, 0.38f},
    {"Saturn",  0.88f, 0.047f, 0.28f, 0.91f, 0.79f, 0.48f}
};

void circle(float x, float y, float radius, float r, float g, float b, int segments=64) {
    glColor3f(r,g,b);
    glBegin(GL_TRIANGLE_FAN);
    glVertex2f(x,y);
    for (int i=0; i<=segments; ++i) {
        float a = 2.0f*PI*i/segments;
        glVertex2f(x+std::cos(a)*radius, y+std::sin(a)*radius);
    }
    glEnd();
}
void orbit(float radius) {
    glColor4f(0.40f,0.48f,0.58f,0.48f);
    glBegin(GL_LINE_LOOP);
    for(int i=0;i<180;i++) { float a=2*PI*i/180; glVertex2f(std::cos(a)*radius,std::sin(a)*radius); }
    glEnd();
}
void text(float x,float y,const std::string& s,void* font=GLUT_BITMAP_HELVETICA_12) {
    glRasterPos2f(x,y);
    for(unsigned char c:s) glutBitmapCharacter(font,c);
}
void display() {
    glClear(GL_COLOR_BUFFER_BIT);
    glMatrixMode(GL_MODELVIEW); glLoadIdentity();
    // Decorative stars, fixed positions for a stable background.
    glPointSize(2.0f); glColor3f(0.72f,0.78f,0.90f); glBegin(GL_POINTS);
    for(int i=0;i<90;i++) { float x=std::sin(i*91.7f)*0.97f, y=std::cos(i*37.3f)*0.91f; glVertex2f(x,y); }
    glEnd();
    for(const auto& p:planets) orbit(p.orbit);
    // Sun glow and body
    circle(0,0,0.095f,0.95f,0.30f,0.04f);
    circle(0,0,0.070f,1.0f,0.78f,0.12f);
    text(-0.026f,-0.125f,"Sun");
    for(size_t i=0;i<planets.size();++i) {
        const auto& p=planets[i];
        float a=simTime*p.angularSpeed + (float)i*0.8f;
        float x=std::cos(a)*p.orbit, y=std::sin(a)*p.orbit;
        circle(x,y,p.radius,p.r,p.g,p.b);
        if(i==5) { // Saturn's simple ring
            glColor3f(0.86f,0.76f,0.56f); glLineWidth(2.0f); glBegin(GL_LINE_LOOP);
            for(int k=0;k<48;k++){float t=2*PI*k/48; glVertex2f(x+std::cos(t)*p.radius*1.65f,y+std::sin(t)*p.radius*0.55f);}
            glEnd(); glLineWidth(1.0f);
        }
        text(x+p.radius+0.012f,y+0.012f,p.name);
    }
    glColor3f(0.88f,0.91f,0.96f);
    text(-0.96f,0.91f,"2D SOLAR SYSTEM  |  OpenGL Simulation",GLUT_BITMAP_HELVETICA_18);
    text(-0.96f,-0.94f,std::string("SPACE: ")+(paused?"Resume":"Pause")+"    +/-: Speed ("+std::to_string(speedFactor).substr(0,3)+"x)    R: Reset    ESC: Quit");
    glutSwapBuffers();
}
void timer(int) { if(!paused) simTime += 0.012f*speedFactor; glutPostRedisplay(); glutTimerFunc(16,timer,0); }
void keyboard(unsigned char key,int,int) {
    switch(key) {
        case 27: std::exit(0); break;
        case ' ': paused=!paused; break;
        case '+': case '=': speedFactor=std::min(4.0f,speedFactor+0.25f); break;
        case '-': case '_': speedFactor=std::max(0.25f,speedFactor-0.25f); break;
        case 'r': case 'R': simTime=0.0f; speedFactor=1.0f; paused=false; break;
    }
    glutPostRedisplay();
}
void reshape(int w,int h) {
    glViewport(0,0,w,h); glMatrixMode(GL_PROJECTION); glLoadIdentity();
    float aspect=(float)w/(float)h;
    if(aspect>=1.0f) glOrtho(-aspect,aspect,-1.0,1.0,-1.0,1.0);
    else glOrtho(-1.0,1.0,-1.0/aspect,1.0/aspect,-1.0,1.0);
    glMatrixMode(GL_MODELVIEW);
}
int main(int argc,char** argv) {
    glutInit(&argc,argv); glutInitDisplayMode(GLUT_DOUBLE|GLUT_RGB);
    glutInitWindowSize(1000,720); glutCreateWindow("2D Solar System - Computer Graphics");
    glClearColor(0.025f,0.035f,0.075f,1.0f); glEnable(GL_BLEND); glBlendFunc(GL_SRC_ALPHA,GL_ONE_MINUS_SRC_ALPHA);
    glutDisplayFunc(display); glutReshapeFunc(reshape); glutKeyboardFunc(keyboard); glutTimerFunc(0,timer,0);
    glutMainLoop(); return 0;
}
