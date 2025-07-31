<body>
  <h1>📦 Docker-Based WordPress Setup (With TLS & Networked Containers)</h1>

  <h2>✅ General Setup</h2>
  <ol>
    <li>Create a custom <strong>Docker network</strong> for container communication.</li>
    <li>Create two <strong>Docker volumes</strong>:
      <ul>
        <li>One for WordPress <em>database</em>.</li>
        <li>One for WordPress <em>site files</em>.</li>
      </ul>
    </li>
  </ol>

  <h2>🛠️ Individual Containers</h2>

  <h3>🔹 NGINX Container (TLS 1.2/1.3 only)</h3>
  <ol>
    <li>Set up a container with <strong>NGINX</strong>.</li>
    <li>Configure NGINX to accept <strong>HTTPS only</strong>, using <code>TLSv1.2</code> and <code>TLSv1.3</code>.</li>
    <li>Configure it to <strong>proxy requests</strong> to the WordPress container.</li>
  </ol>

  <h3>🔹 WordPress (php-fpm) Container</h3>
  <ol>
    <li>Set up a container with <strong>WordPress</strong> using <strong>php-fpm only</strong> (no NGINX).</li>
    <li>Mount the volume for <strong>site files</strong> to this container.</li>
    <li>Ensure php-fpm is listening and correctly configured to handle requests.</li>
  </ol>

  <h3>🔹 MariaDB Container</h3>
  <ol>
    <li>Set up a container running <strong>MariaDB</strong> (no NGINX).</li>
    <li>Mount the volume for <strong>database data</strong>.</li>
    <li>Set up the database name, user, and password for WordPress.</li>
  </ol>

  <h2>🔗 Final Steps</h2>
  <ol>
    <li>Connect all containers to the <strong>custom Docker network</strong>.</li>
    <li>Test container communication:
      <ul>
        <li><code>MariaDB ↔ WordPress ↔ NGINX</code></li>
      </ul>
    </li>
    <li>Access the site through <strong>HTTPS</strong> and verify everything is working.</li>
  </ol>
</body>
</html>
