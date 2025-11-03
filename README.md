# Shader<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Tentacle Music Pulse Shader</title>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      overflow: hidden;
      background: black;
      height: 100%;
      width: 100%;
    }
    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <canvas id="glcanvas"></canvas>
  <script>
    const canvas = document.getElementById("glcanvas");
    const gl = canvas.getContext("webgl");

    function resizeCanvas() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      gl.viewport(0, 0, canvas.width, canvas.height);
      gl.uniform2f(iResolutionLocation, canvas.width, canvas.height);
    }

    const vertexShaderSource = `
      attribute vec2 a_position;
      void main() {
        gl_Position = vec4(a_position, 0.0, 1.0);
      }
    `;

    const fragmentShaderSource = `
      precision highp float;
      uniform float iTime;
      uniform vec2 iResolution;

      void main() {
        vec2 fragCoord = gl_FragCoord.xy;
        vec2 uv = fragCoord / iResolution.xy;
        uv = uv * 2.0 - 1.0;
        uv.x *= iResolution.x / iResolution.y;

        float r = length(uv);
        float angle = atan(uv.y, uv.x);

        vec2 bgUV = uv;
        bgUV.x += 0.1 * sin(iTime + uv.y * 3.0);
        bgUV.y += 0.1 * cos(iTime + uv.x * 3.0);
        float bgPattern = sin(bgUV.x * 5.0) * cos(bgUV.y * 5.0);
        vec3 backgroundColor = vec3(0.1, 0.2, 0.3) + 0.1 * bgPattern;

        float tentacleWave = sin(angle * 6.0 + r * 5.0 - iTime * 2.0);
        float tentacleMask = smoothstep(0.2, 0.0, abs(tentacleWave));
        float glowMask = smoothstep(0.4, 0.0, abs(tentacleWave));
        vec3 tentacleColor = vec3(
            0.5 + 0.5 * sin(iTime + angle),
            0.5 + 0.5 * cos(iTime + r * 3.0),
            0.5 + 0.5 * sin(iTime + angle + r)
        );
        vec3 glowColor = vec3(1.0, 0.8, 0.5) * glowMask * 0.3;

        float membraneRadius = 0.2 + 0.05 * sin(iTime * 4.0);
        float vibration = 0.02 * sin(30.0 * r - iTime * 10.0);
        float membrane = smoothstep(membraneRadius + vibration, membraneRadius - 0.05 + vibration, r);
        vec3 membraneColor = vec3(0.8, 0.2, 0.1) * membrane;

        float rings = sin(30.0 * r - iTime * 5.0);
        float ringMask = smoothstep(0.02, 0.0, abs(rings));
        vec3 ringColor = vec3(0.9, 0.6, 0.3) * ringMask * 0.2;

        vec3 notes = vec3(0.0);
        float noteSize = 0.015;

        for (int i = 0; i < 6; i++) {
            float fi = float(i);
            float radius = 0.15 + 0.05 * fi;
            float speed = 1.5 + fi * 0.3;
            float phase = fi * 1.2;
            vec2 pos = vec2(
                radius * sin(iTime * speed + phase),
                radius * cos(iTime * speed + phase)
            );

            float body = smoothstep(noteSize, 0.0, length(uv - pos));
            vec2 stemPos = uv - (pos + vec2(0.01, 0.0));
            float stem = step(abs(stemPos.x), 0.005) * step(abs(stemPos.y), 0.03);

            notes += vec3(1.0) * (body + stem);
        }

        vec3 finalColor = backgroundColor + glowColor + membraneColor + ringColor + notes;
        finalColor = mix(finalColor, tentacleColor, tentacleMask);

        gl_FragColor = vec4(finalColor, 1.0);
      }
    `;

    function createShader(gl, type, source) {
      const shader = gl.createShader(type);
      gl.shaderSource(shader, source);
      gl.compileShader(shader);
      return shader;
    }

    const vertexShader = createShader(gl, gl.VERTEX_SHADER, vertexShaderSource);
    const fragmentShader = createShader(gl, gl.FRAGMENT_SHADER, fragmentShaderSource);

    const program = gl.createProgram();
    gl.attachShader(program, vertexShader);
    gl.attachShader(program, fragmentShader);
    gl.linkProgram(program);
    gl.useProgram(program);

    const positionLocation = gl.getAttribLocation(program, "a_position");
    const buffer = gl.createBuffer();
    gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([
      -1, -1, 1, -1, -1, 1,
      -1, 1, 1, -1, 1, 1
    ]), gl.STATIC_DRAW);
    gl.enableVertexAttribArray(positionLocation);
    gl.vertexAttribPointer(positionLocation, 2, gl.FLOAT, false, 0, 0);

    const iTimeLocation = gl.getUniformLocation(program, "iTime");
    const iResolutionLocation = gl.getUniformLocation(program, "iResolution");

    resizeCanvas();
    window.addEventListener("resize", resizeCanvas);

    function render(time) {
      gl.uniform1f(iTimeLocation, time * 0.001);
      gl.drawArrays(gl.TRIANGLES, 0, 6);
      requestAnimationFrame(render);
    }
    requestAnimationFrame(render);
  </script>
</body>
</html>
