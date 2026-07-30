<script>
  let isLogin = true;
  let email = 'phamducquy@example.com';
  let password = '';
  let fullName = '';
  let showPassword = false;
  let rememberMe = true;
  let isLoading = false;
  let isLoggedIn = false;
  let user = null;
  let errorMessage = '';

  function toggleMode() {
    isLogin = !isLogin;
    errorMessage = '';
  }

  function togglePasswordVisibility() {
    showPassword = !showPassword;
  }

  function handleSubmit() {
    errorMessage = '';

    if (!email || !email.includes('@')) {
      errorMessage = 'Vui lòng nhập Email hợp lệ!';
      return;
    }

    if (!password || password.length < 6) {
      errorMessage = 'Mật khẩu phải từ 6 ký tự trở lên!';
      return;
    }

    if (!isLogin && !fullName.trim()) {
      errorMessage = 'Vui lòng nhập Họ và tên!';
      return;
    }

    isLoading = true;

    // Giả lập kết nối API Đăng nhập / Đăng ký
    setTimeout(() => {
      isLoading = false;
      isLoggedIn = true;
      user = {
        name: isLogin ? 'Phạm Đức Quý' : fullName,
        email: email,
        avatar: 'https://api.dicebear.com/7.x/avataaars/svg?seed=PhamDucQuy',
        role: 'Full-Stack Developer'
      };
    }, 1200);
  }

  function handleLogout() {
    isLoggedIn = false;
    user = null;
    password = '';
  }
</script>

<main class="container">
  <div class="background-glow"></div>

  {#if isLoggedIn}
    <!-- Màn hình chào mừng sau khi Đăng nhập thành công -->
    <div class="glass-card profile-card">
      <div class="avatar-wrapper">
        <img src={user.avatar} alt="User Avatar" class="avatar" />
        <span class="status-indicator"></span>
      </div>

      <h1 class="welcome-title">Xin chào2, {user.name}! 🎉</h1>
      <p class="user-role">{user.role}</p>

      <div class="info-badge">
        <span class="badge-icon">📧</span>
        <span>{user.email}</span>
      </div>

      <div class="success-alert">
        <span>✨ Đã xác thực thành công bằng <strong>Svelte 5 Reactive State</strong>!</span>
      </div>

      <button class="btn btn-secondary" on:click={handleLogout}>
        🚪 Đăng xuất
      </button>
    </div>
  {:else}
    <!-- Form Đăng nhập / Đăng ký Svelte -->
    <div class="glass-card login-card">
      <div class="card-header">
        <div class="brand-logo">
          <span class="logo-icon">🔥</span>
          <span class="logo-text">Svelte Auth</span>
        </div>
        <p class="subtitle">Trải nghiệm đăng nhập nhanh mượt với Svelte</p>
      </div>

      <!-- Tab Switcher -->
      <div class="tab-switcher">
        <button 
          class="tab-btn {isLogin ? 'active' : ''}" 
          on:click={() => { isLogin = true; errorMessage = ''; }}>
          Đăng Nhập
        </button>
        <button 
          class="tab-btn {!isLogin ? 'active' : ''}" 
          on:click={() => { isLogin = false; errorMessage = ''; }}>
          Đăng Ký
        </button>
      </div>

      {#if errorMessage}
        <div class="error-box">
          <span>⚠️ {errorMessage}</span>
        </div>
      {/if}

      <form on:submit|preventDefault={handleSubmit} class="auth-form">
        {#if !isLogin}
          <div class="form-group">
            <label for="fullName">Họ và tên</label>
            <div class="input-wrapper">
              <span class="input-icon">👤</span>
              <input 
                id="fullName"
                type="text" 
                bind:value={fullName} 
                placeholder="Nhập họ và tên của bạn"
                required
              />
            </div>
          </div>
        {/if}

        <div class="form-group">
          <label for="email">Địa chỉ Email</label>
          <div class="input-wrapper">
            <span class="input-icon">✉️</span>
            <input 
              id="email"
              type="email" 
              bind:value={email} 
              placeholder="name@company.com"
              required
            />
          </div>
        </div>

        <div class="form-group">
          <label for="password">Mật khẩu</label>
          <div class="input-wrapper">
            <span class="input-icon">🔒</span>
            {#if showPassword}
              <input 
                id="password"
                type="text" 
                bind:value={password} 
                placeholder="••••••••"
                required
              />
            {:else}
              <input 
                id="password"
                type="password" 
                bind:value={password} 
                placeholder="••••••••"
                required
              />
            {/if}
            <button 
              type="button" 
              class="eye-btn" 
              on:click={togglePasswordVisibility}>
              {showPassword ? '🙈' : '👁️'}
            </button>
          </div>
        </div>

        {#if isLogin}
          <div class="form-options">
            <label class="remember-me">
              <input type="checkbox" bind:checked={rememberMe} />
              <span>Ghi nhớ đăng nhập</span>
            </label>
            <a href="#forgot" class="forgot-link" on:click|preventDefault={() => alert('Chức năng Quên mật khẩu!')}>
              Quên mật khẩu?
            </a>
          </div>
        {/if}

        <button type="submit" class="btn btn-primary" disabled={isLoading}>
          {#if isLoading}
            <span class="spinner"></span>
            <span>Đang xử lý...</span>
          {:else}
            <span>{isLogin ? 'Đăng Nhập Ngay' : 'Tạo Tài Khoản Mới'}</span>
          {/if}
        </button>
      </form>

      <div class="divider">
        <span>Hoặc đăng nhập với</span>
      </div>

      <div class="social-login">
        <button class="social-btn" on:click={() => alert('Đăng nhập Google')}>
          <svg width="18" height="18" viewBox="0 0 24 24"><path fill="#EA4335" d="M12 5c1.6 0 3 .6 4.1 1.6l3.1-3.1C17.3 1.7 14.8 1 12 1 7.5 1 3.7 3.6 1.9 7.3l3.7 2.9C6.5 7.2 9 5 12 5z"/><path fill="#4285F4" d="M23.5 12.3c0-.8-.1-1.6-.2-2.3H12v4.5h6.5c-.3 1.5-1.1 2.8-2.4 3.7l3.7 2.9c2.2-2 3.7-5 3.7-8.8z"/><path fill="#FBBC05" d="M5.6 14.8c-.2-.7-.4-1.5-.4-2.3s.2-1.6.4-2.3L1.9 7.3C.7 9.7 0 10.8 0 12s.7 2.3 1.9 4.7l3.7-1.9z"/><path fill="#34A853" d="M12 23c3.2 0 6-1.1 8-3l-3.7-2.9c-1.1.7-2.5 1.2-4.3 1.2-3 0-5.5-2.2-6.4-5.2L1.9 16C3.7 19.7 7.5 23 12 23z"/></svg>
          <span>Google</span>
        </button>
        <button class="social-btn" on:click={() => alert('Đăng nhập GitHub')}>
          <svg width="18" height="18" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
          <span>GitHub</span>
        </button>
      </div>

      <div class="toggle-footer">
        <span>{isLogin ? 'Chưa có tài khoản?' : 'Đã có tài khoản rồi?'}</span>
        <button class="link-btn" on:click={toggleMode}>
          {isLogin ? 'Tạo tài khoản mới' : 'Đăng nhập ngay'}
        </button>
      </div>
    </div>
  {/if}
</main>

<style>
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&display=swap');

  :global(*) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(body) {
    font-family: 'Outfit', -apple-system, BlinkMacSystemFont, sans-serif;
    background-color: #090d16;
    color: #f1f5f9;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
  }

  .container {
    position: relative;
    width: 100%;
    max-width: 440px;
    padding: 20px;
  }

  .background-glow {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 350px;
    height: 350px;
    background: radial-gradient(circle, rgba(255, 62, 0, 0.35) 0%, rgba(139, 92, 246, 0.25) 50%, transparent 70%);
    filter: blur(60px);
    z-index: 0;
    pointer-events: none;
  }

  .glass-card {
    position: relative;
    z-index: 1;
    background: rgba(17, 24, 39, 0.75);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 24px;
    padding: 36px 32px;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  }

  .card-header {
    text-align: center;
    margin-bottom: 24px;
  }

  .brand-logo {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin-bottom: 8px;
  }

  .logo-icon {
    font-size: 28px;
  }

  .logo-text {
    font-size: 24px;
    font-weight: 700;
    background: linear-gradient(135deg, #ff3e00 0%, #ff7b00 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .subtitle {
    font-size: 14px;
    color: #94a3b8;
  }

  .tab-switcher {
    display: flex;
    background: rgba(255, 255, 255, 0.05);
    border-radius: 12px;
    padding: 4px;
    margin-bottom: 20px;
  }

  .tab-btn {
    flex: 1;
    padding: 10px;
    border: none;
    background: transparent;
    color: #94a3b8;
    font-family: inherit;
    font-weight: 600;
    font-size: 14px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .tab-btn.active {
    background: #ff3e00;
    color: #ffffff;
    box-shadow: 0 4px 12px rgba(255, 62, 0, 0.3);
  }

  .error-box {
    background: rgba(239, 68, 68, 0.15);
    border: 1px solid rgba(239, 68, 68, 0.3);
    color: #fca5a5;
    padding: 10px 14px;
    border-radius: 10px;
    font-size: 13px;
    margin-bottom: 16px;
    text-align: center;
  }

  .auth-form {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  label {
    font-size: 13px;
    font-weight: 500;
    color: #cbd5e1;
  }

  .input-wrapper {
    position: relative;
    display: flex;
    align-items: center;
  }

  .input-icon {
    position: absolute;
    left: 14px;
    font-size: 16px;
    pointer-events: none;
  }

  input {
    width: 100%;
    padding: 12px 14px 12px 42px;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    color: #ffffff;
    font-family: inherit;
    font-size: 14px;
    transition: all 0.2s ease;
  }

  input:focus {
    outline: none;
    border-color: #ff3e00;
    background: rgba(255, 255, 255, 0.08);
    box-shadow: 0 0 0 3px rgba(255, 62, 0, 0.2);
  }

  .eye-btn {
    position: absolute;
    right: 12px;
    background: transparent;
    border: none;
    cursor: pointer;
    font-size: 16px;
  }

  .form-options {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 13px;
  }

  .remember-me {
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
    color: #94a3b8;
  }

  .remember-me input {
    width: auto;
    accent-color: #ff3e00;
  }

  .forgot-link {
    color: #ff7b00;
    text-decoration: none;
  }

  .forgot-link:hover {
    text-decoration: underline;
  }

  .btn {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 8px;
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 12px;
    font-family: inherit;
    font-weight: 600;
    font-size: 15px;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .btn-primary {
    background: linear-gradient(135deg, #ff3e00 0%, #ff7b00 100%);
    color: white;
    box-shadow: 0 4px 15px rgba(255, 62, 0, 0.35);
  }

  .btn-primary:hover:not(:disabled) {
    transform: translateY(-1px);
    box-shadow: 0 6px 20px rgba(255, 62, 0, 0.45);
  }

  .btn-primary:disabled {
    opacity: 0.7;
    cursor: not-allowed;
  }

  .btn-secondary {
    background: rgba(255, 255, 255, 0.08);
    color: #f1f5f9;
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .btn-secondary:hover {
    background: rgba(255, 255, 255, 0.15);
  }

  .spinner {
    width: 18px;
    height: 18px;
    border: 2px solid rgba(255, 255, 255, 0.3);
    border-top-color: white;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .divider {
    display: flex;
    align-items: center;
    text-align: center;
    margin: 20px 0;
    color: #64748b;
    font-size: 12px;
  }

  .divider::before, .divider::after {
    content: '';
    flex: 1;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  .divider span {
    padding: 0 10px;
  }

  .social-login {
    display: flex;
    gap: 12px;
  }

  .social-btn {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding: 10px;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    color: #cbd5e1;
    font-family: inherit;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    transition: background 0.2s ease;
  }

  .social-btn:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  .toggle-footer {
    text-align: center;
    margin-top: 20px;
    font-size: 13px;
    color: #94a3b8;
  }

  .link-btn {
    background: transparent;
    border: none;
    color: #ff7b00;
    font-family: inherit;
    font-weight: 600;
    cursor: pointer;
    margin-left: 4px;
  }

  .link-btn:hover {
    text-decoration: underline;
  }

  /* Profile Card Styles */
  .profile-card {
    text-align: center;
  }

  .avatar-wrapper {
    position: relative;
    display: inline-block;
    margin-bottom: 16px;
  }

  .avatar {
    width: 80px;
    height: 80px;
    border-radius: 50%;
    border: 3px solid #ff3e00;
    background: #1e293b;
  }

  .status-indicator {
    position: absolute;
    bottom: 4px;
    right: 4px;
    width: 14px;
    height: 14px;
    background: #22c55e;
    border: 2px solid #090d16;
    border-radius: 50%;
  }

  .welcome-title {
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 4px;
  }

  .user-role {
    font-size: 14px;
    color: #94a3b8;
    margin-bottom: 16px;
  }

  .info-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(255, 255, 255, 0.05);
    padding: 8px 16px;
    border-radius: 20px;
    font-size: 13px;
    margin-bottom: 20px;
  }

  .success-alert {
    background: rgba(34, 197, 94, 0.15);
    border: 1px solid rgba(34, 197, 94, 0.3);
    color: #86efac;
    padding: 12px;
    border-radius: 12px;
    font-size: 13px;
    margin-bottom: 24px;
  }
</style>
