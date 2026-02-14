
var canvas;
var gl;

var program;

var near = 1;
var far = 100;


var left = -6.0;
var right = 6.0;
var ytop =6.0;
var bottom = -6.0;


var lightPosition2 = vec4(100.0, 100.0, 100.0, 1.0 );
var lightPosition = vec4(0.0, 0.0, 100.0, 1.0 );

var lightAmbient = vec4(0.2, 0.2, 0.2, 1.0 );
var lightDiffuse = vec4( 1.0, 1.0, 1.0, 1.0 );
var lightSpecular = vec4( 1.0, 1.0, 1.0, 1.0 );

var materialAmbient = vec4( 1.0, 0.0, 1.0, 1.0 );
var materialDiffuse = vec4( 1.0, 0.8, 0.0, 1.0 );
var materialSpecular = vec4( 0.4, 0.4, 0.4, 1.0 );
var materialShininess = 30.0;

var ambientColor, diffuseColor, specularColor;

var modelMatrix, viewMatrix, modelViewMatrix, projectionMatrix, normalMatrix;
var modelViewMatrixLoc, projectionMatrixLoc, normalMatrixLoc;
var eye;
var at = vec3(0.0, 0.0, 0.0);
var up = vec3(0.0, 1.0, 0.0);

var RX = 0;
var RY = 0;
var RZ = 0;

var MS = []; // The modeling matrix stack
var TIME = 0.0; // Realtime
var dt = 0.0;
var prevTime = 0.0;
var resetTimerFlag = true;
var animFlag = false;
var controller;

// These are used to store the current state of objects.
// In animation it is often useful to think of an object as having some DOF
// Then the animation is simply evolving those DOF over time. You could very easily make a higher level object that stores these as Position, Rotation (and also Scale!)
var sphereRotation = [0,1,0];
var spherePosition = [-4,0,0];

var cubeRotation = [0,0,0];
var cubePosition = [-1,0,0];

var cylinderRotation = [0,0,0];
var cylinderPosition = [1.1,0,0];

var coneRotation = [0,0,0];
var conePosition = [3,0,0];

var spacemanPosition = [0,0,0];
var leftarmAngle = 0;
var rightarmAngle = 0;
var leftUpLegAngle = 0;
var leftKneeAngle = 0;
var rightUpLegAngle = 0;
var rightKneeAngle = 0;

var leftarmVel = 60;
var rightarmVel = -60;
var leftKneeVel = 60;
var rightHipMV;
var rightKneeMV;


//initialize star position
let stars = [];
let numStars = 80;

// Setting the colour which is needed during illumination of a surface
function setColor(c)
{
    ambientProduct = mult(lightAmbient, c);
    diffuseProduct = mult(lightDiffuse, c);
    specularProduct = mult(lightSpecular, materialSpecular);
    
    gl.uniform4fv( gl.getUniformLocation(program,
                                         "ambientProduct"),flatten(ambientProduct) );
    gl.uniform4fv( gl.getUniformLocation(program,
                                         "diffuseProduct"),flatten(diffuseProduct) );
    gl.uniform4fv( gl.getUniformLocation(program,
                                         "specularProduct"),flatten(specularProduct) );
    gl.uniform4fv( gl.getUniformLocation(program,
                                         "lightPosition"),flatten(lightPosition) );
    gl.uniform1f( gl.getUniformLocation(program, 
                                        "shininess"),materialShininess );
}

window.onload = function init() {

    canvas = document.getElementById( "gl-canvas" );
    canvas.width = 512;
    canvas.height = 512;
    
    gl = WebGLUtils.setupWebGL( canvas );
    if ( !gl ) { alert( "WebGL isn't available" ); }

    gl.viewport( 0, 0, canvas.width, canvas.height );
    gl.clearColor( 0, 0, 0, 1.0 ); // background = black
    
    gl.enable(gl.DEPTH_TEST);

    //
    //  Load shaders and initialize attribute buffers
    //
    program = initShaders( gl, "vertex-shader", "fragment-shader" );
    gl.useProgram( program );
    

    setColor(materialDiffuse);
	
	// Initialize some shapes, note that the curved ones are procedural which allows you to parameterize how nice they look
	// Those number will correspond to how many sides are used to "estimate" a curved surface. More = smoother
    Cube.init(program);
    Cylinder.init(20,program);
    Cone.init(20,program);
    Sphere.init(36,program);
    initStars()

    let starPosition = vec3(0, 0, -5); // X, Y, Z in world space

    // Matrix uniforms
    modelViewMatrixLoc = gl.getUniformLocation( program, "modelViewMatrix" );
    normalMatrixLoc = gl.getUniformLocation( program, "normalMatrix" );
    projectionMatrixLoc = gl.getUniformLocation( program, "projectionMatrix" );
    
    // Lighting Uniforms
    gl.uniform4fv( gl.getUniformLocation(program, 
       "ambientProduct"),flatten(ambientProduct) );
    gl.uniform4fv( gl.getUniformLocation(program, 
       "diffuseProduct"),flatten(diffuseProduct) );
    gl.uniform4fv( gl.getUniformLocation(program, 
       "specularProduct"),flatten(specularProduct) );	
    gl.uniform4fv( gl.getUniformLocation(program, 
       "lightPosition"),flatten(lightPosition) );
    gl.uniform1f( gl.getUniformLocation(program, 
       "shininess"),materialShininess );


    document.getElementById("animToggleButton").onclick = function() {
        if( animFlag ) {
            animFlag = false;
        }
        else {
            animFlag = true;
            resetTimerFlag = true;
            window.requestAnimFrame(render);
        }
        //console.log(animFlag);
    };

    render(0);
}

// Sets the modelview and normal matrix in the shaders
function setMV() {
    modelViewMatrix = mult(viewMatrix,modelMatrix);
    gl.uniformMatrix4fv(modelViewMatrixLoc, false, flatten(modelViewMatrix) );
    normalMatrix = inverseTranspose(modelViewMatrix);
    gl.uniformMatrix4fv(normalMatrixLoc, false, flatten(normalMatrix) );
}

// Sets the projection, modelview and normal matrix in the shaders
function setAllMatrices() {
    gl.uniformMatrix4fv(projectionMatrixLoc, false, flatten(projectionMatrix) );
    setMV();   
}

// Draws a 2x2x2 cube center at the origin
// Sets the modelview matrix and the normal matrix of the global program
// Sets the attributes and calls draw arrays
function drawCube() {
    setMV();
    Cube.draw();
}

// Draws a sphere centered at the origin of radius 1.0.
// Sets the modelview matrix and the normal matrix of the global program
// Sets the attributes and calls draw arrays
function drawSphere() {
    setMV();
    Sphere.draw();
}

// Draws a cylinder along z of height 1 centered at the origin
// and radius 0.5.
// Sets the modelview matrix and the normal matrix of the global program
// Sets the attributes and calls draw arrays
function drawCylinder() {
    setMV();
    Cylinder.draw();
}

// Draws a cone along z of height 1 centered at the origin
// and base radius 1.0.
// Sets the modelview matrix and the normal matrix of the global program
// Sets the attributes and calls draw arrays
function drawCone() {
    setMV();
    Cone.draw();
}

// Post multiples the modelview matrix with a translation matrix
// and replaces the modeling matrix with the result, x, y, and z are the translation amounts for each axis
function gTranslate(x,y,z) {
    modelMatrix = mult(modelMatrix,translate([x,y,z]));
}

// Post multiples the modelview matrix with a rotation matrix
// and replaces the modeling matrix with the result, theta is the rotation amount, x, y, z are the components of an axis vector (angle, axis rotations!)
function gRotate(theta,x,y,z) {
    modelMatrix = mult(modelMatrix,rotate(theta,[x,y,z]));
}

// Post multiples the modelview matrix with a scaling matrix
// and replaces the modeling matrix with the result, x, y, and z are the scale amounts for each axis
function gScale(sx,sy,sz) {
    modelMatrix = mult(modelMatrix,scale(sx,sy,sz));
}

// Pops MS and stores the result as the current modelMatrix
function gPop() {
    modelMatrix = MS.pop();
}

// pushes the current modelViewMatrix in the stack MS
function gPush() {
    MS.push(modelMatrix);
}
function initStars(){
    stars = [];
    for (let i = 0 ; i < numStars; i++){
        let star = { 
            x: left + Math.random() * (right - left),
            y: bottom + Math.random() * (ytop - bottom), 
            z: -Math.random() * 20 - 5,    
            scale: Math.random() * 0.04 + 0.01, // random size
            speed: 1 + Math.random() * 1,       
    }
    stars.push(star);
    }
}

function drawSpaceman() {
    gPush();

        // Torso Stack
        gPush();
            gScale(0.9, 1.5, 0.4); // tall body
            setColor(vec4(0.8, 0.8, 0.8, 1)); // light gray suit
            drawCube();

            gPush(); //start Patch
                gTranslate(-0.5,0.5,1)
                gScale(0.2, 0.2,0.05);
                setColor(vec4(0.10, 0.22, 0.65, 1.0));
                drawSphere();
            gPop();

            gPush(); //start buttons
                gTranslate(-0.5,-0.2,1)
                gScale(1/0.9, 1/1.5, 1/0.4);
                gScale(0.2,0.2,0.2);
                setColor(vec4(0.10, 0.22, 0.65, 1.0));
                drawSphere();
            gPop();

             gPush(); //start buttons
                gTranslate(-0.5,-0.6,1)
                gScale(1/0.9, 1/1.5, 1/0.4);
                gScale(0.2,0.2,0.2);
                setColor(vec4(0.10, 0.22, 0.65, 1.0));
                drawSphere();
            gPop();

            gPush(); //start buttons
                gTranslate(0.4,-0.6,1)
                gScale(1/0.9, 1/1.5, 1/0.4);
                gScale(0.2,0.2,0.2);
                setColor(vec4(0.10, 0.22, 0.65, 1.0));
                drawSphere();
            gPop();
              gPush(); //start buttons
                gTranslate(0.4, 0 ,1)
                gScale(1/0.9, 1/1.5, 1/0.4);
                gScale(0.2,0.2,0.2);
                setColor(vec4(0.10, 0.22, 0.65, 1.0));
                drawSphere();
            gPop();
        gPop();


    // HELMET Stack
         gPush();
            gTranslate(0, 2, 0); // above torso
            gScale(0.6, 0.6, 0.6);
            setColor(vec4(0.9, 0.9, 0.95, 1));
            drawSphere();
        gPop();

// VISOR
        gPush();
            gTranslate(0.05, 2, 0.6); // slightly forward
            gScale(0.55, 0.335, 0.25); // flattened
            setColor(vec4(0.2, 0.4, 0.8, 0.8)); // blue glass
            drawSphere();
        gPop()
//ARMS
        gPush();
            gTranslate(-0.9, 0.8, 0); // left shoulder
            gRotate(-25, 0, 0, 1);
            gRotate(leftarmAngle, 0, 0, 1);
            gTranslate(0, -0.6, 0);  // move pivot to top
            gScale(0.25, 1.2, 0.25);
            setColor(vec4(0.8, 0.8, 0.85, 1));
            drawCube();
        gPop();

        gPush();
            gTranslate(0.9, 0.8, 0); // right shoulder
            gRotate(25, 0, 0, 1);
            gRotate(rightarmAngle, 0, 0, 1);
            gTranslate(0, -0.6, 0);  // move pivot to top
            gScale(0.25, 1.2, 0.25);
            setColor(vec4(0.8, 0.8, 0.85, 1));
            drawCube();
        gPop();

//Legs//

    gPush();//Start Right Leg
            gTranslate(0.48, -1.5, 0.15);   // hip pivot
            gRotate(rightHipMV, 1, 0, 0);
            
            gPush();//start thigh
                gTranslate(0.0, -1.0, 0.0);     // <- key fix: -1.0 (half of height 2)
                gScale(0.25, 1.0, 0.25);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();


            gTranslate(0.0, -2.0, 0.0);
            gRotate(rightKneeMV, 1, 0, 0);

            gPush();//start shin
                gTranslate(0.0, -1.0, 0.0);
                gScale(0.25, 1.0, 0.25);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();
        
            gTranslate(0,-2, 0.2); // RIGHT foot

    
        //     gRotate(20, 1, 0, 0);   // slight angle
             gPush();// start foot
                gScale(0.3, 0.1, 0.5);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();
        gPop();


        
    gPush();//Start Left Leg
            gTranslate(-0.48, -1.5, 0.15);   // hip pivot
            gRotate(rightHipMV, 1, 0, 0);
            
            gPush(); //Start thigh
                gTranslate(0.0, -1.0, 0.0);     // <- key fix: -1.0 (half of height 2)
                gScale(0.25, 1.0, 0.25);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();


             gTranslate(0.0, -2.0, 0.0);
            gRotate(rightKneeMV, 1, 0, 0);

            gPush();//start shin
            gTranslate(0.0, -1.0, 0.0);
                gScale(0.25, 1.0, 0.25);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();
            
            gTranslate(0,-2, 0.2); // RIGHT foot pivot
        //     gRotate(20, 1, 0, 0);   // slight angle
            gPush();
                gScale(0.3, 0.1, 0.5);
                setColor(vec4(0.8, 0.8, 0.85, 1));
                drawCube();
            gPop();
        gPop();      
    gPop();

}

function drawJelly(){
    //OCW
    gPush();
        gPush();//Start Jelly head
            gScale(1,0.5,1);
            setColor(vec4(1, 0.8, 0.85, 1));
            drawSphere();
        gPop();
    
        gPush(); //Start Jelly Body
            gTranslate(0,-0.5,0)
            setColor(vec4(1, 0.8, 0.85, 1));
            gScale(0.6, 0.3, 0.5);
            drawSphere();
        gPop();

        
        gPush(); //start Tenticles
            gTranslate(0,-0.8,0);

            gPush();// Tenticle 1
                gTranslate(-0.5,0,0);
                gScale(0.7,0.7,0.7);
                setColor(vec4(1, 1, 0.85, 1));
                drawTenticles();
            gPop();

            gPush(); // Tenticle (middle)
                gTranslate(0,0,0);
                gScale(0.7,0.7,0.7);
                setColor(vec4(1, 1, 0.85, 1));
                drawTenticles();
            gPop();

       
            gPush(); //Start Tenticle 3
                gTranslate(0.5,0,0);
                gScale(0.7,0.7,0.7);
                setColor(vec4(1, 1, 0.85, 1));
                drawTenticles();
            gPop();
        gPop();
        
    gPop();
}

function drawTenticles(){
    var w = 2.0 * Math.PI * 0.2
    var h = 0;

    let x0 = 15 * Math.cos(w * TIME + h);
    gRotate(x0, 0, 0, 1);
    gPush();
        gPush(); //single tenticle segment
            gScale(0.2,0.5,0.5);
            gScale(1,1,0.5);
            drawSphere();
        gPop();

        gTranslate(0,-0.9,0)

        let x1 = 20 * Math.cos(w * TIME + h);
        gRotate(x1, 0, 0, 1);
        gPush(); //second tenticle segment
            gScale(0.2,0.5,0.5);
            gScale(1,1,0.5);
            drawSphere();
        gPop();

        gTranslate(0,-0.9,0)
        let x2 = 20 * Math.cos(w * TIME + h + 2);
        gRotate(x2, 0, 0, 1);
        gPush(); //thirdtenticle segment
            gScale(0.2,0.5,0.5);
            gScale(1,1,0.5);
            drawSphere();
        gPop();

        gTranslate(0,-0.9,0)
        let x3 = 20 * Math.cos(w * TIME + h + 3);
        gRotate(x3, 0, 0, 1);
        gPush(); //forth tenticle segment
            gScale(0.2,0.5,0.5);
            gScale(1,1,0.5);
            drawSphere();
        gPop();

        gTranslate(0,-0.9,0)
        let x4 = 20 * Math.cos(w * TIME + h + 4);
        gRotate(x4, 0, 0, 1);
        gPush(); //fifth tenticle segment
            gScale(0.2,0.5,0.5);
            gScale(1,1,0.5);
            drawSphere();
        gPop();
    gPop();



}


function render(timestamp) {
    
    gl.clear( gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
    
    eye = vec3(0,0,10);
    MS = []; // Initialize modeling matrix stack
	
	// initialize the modeling matrix to identity
    modelMatrix = mat4();
    
    // set the camera matrix
    viewMatrix = lookAt(eye, at , up);
   
    // set the projection matrix
    projectionMatrix = ortho(left, right, bottom, ytop, near, far);
    
    
    // set all the matrices
    setAllMatrices();
    
	if( animFlag )
    {
		// dt is the change in time or delta time from the last frame to this one
		// in animation typically we have some property or degree of freedom we want to evolve over time
		// For example imagine x is the position of a thing.
		// To get the new position of a thing we do something called integration
		// the simpelst form of this looks like:
		// x_new = x + v*dt
		// That is, the new position equals the current position + the rate of of change of that position (often a velocity or speed) times the change in time
		// We can do this with angles or positions, the whole x,y,z position, or just one dimension. It is up to us!
		dt = (timestamp - prevTime) / 1000.0;
		prevTime = timestamp;
        TIME += dt

        leftarmAngle  = 15 * Math.sin(TIME);
        rightarmAngle  = 15 * Math.sin(TIME + Math.PI);
    
        rightHipMV = 5 * Math.sin(2 * TIME);
        rightKneeMV = 10 + Math.max(0, Math.sin(TIME + Math.PI + 0.5)) * 25;
	
	}

for (let star of stars) {
    star.x += star.speed * dt;

    // recycle if it goes offscreen
    if (star.x > right + 1){
        star.z = -Math.random() * 20 - 5;
        star.x = left - 1,  // X position
        star.y = bottom + Math.random() * (ytop - bottom); // Y position   
    }
}

    //Stars
for (let star of stars){
    gPush();
            gTranslate(star.x, star.y, star.z);
            gScale(star.scale, star.scale, star.scale);
            setColor(vec4(1, 1, 1, 1));
            drawSphere();
     gPop();
}
//WCS
//SPACEMAN
    gPush();
        gTranslate(0, 0, 0);   // move into view
        gScale(0.7,0.7,0.7)
        gRotate(30, 0, 1, 0);   // turn him
        gTranslate(Math.sin(TIME) * 2 , 0 , 0); 
        gTranslate(0, Math.sin(TIME) * 2 , 0 ); 
        gRotate(20, 1, 0, 0);  // tilt him
        //gRotate(TIME * 120, 0, 1, 0);
        drawSpaceman();   
    gPop();

//JELLY
    gPush();
        gRotate(TIME * 25, 0, 1, 0);
        gTranslate(5,0.2,0);
        gRotate(90, 0, 1, 0);

        gPush();
           gRotate(-90, 0, 0 , 1);
            drawJelly();
        gPop();
    gPop();

    if( animFlag )
        window.requestAnimFrame(render);
}