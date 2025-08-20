<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI微信 - 角色扮演互动</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #ffeff3; /* 浅粉色主题 */
            --wechat-green: #07C160;
            --bubble-left: #FFFFFF;
            --bubble-right: #95EC69;
            --tab-active: #07C160;
            --header-height: 50px;
            --footer-height: 60px;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "PingFang SC", "Helvetica Neue", Arial, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ffd7e4, #c1f0ff);
        }
        
        .phone-mockup {
            width: 390px;
            height: 844px;
            background: #fff;
            border-radius: 40px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
            position: relative;
            display: flex;
            flex-direction: column;
            border: 12px solid #1a1a1a;
        }
        
        .phone-notch {
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 30px;
            background: #1a1a1a;
            border-radius: 0 0 20px 20px;
            z-index: 10;
        }
        
        /* ===== 头部样式 ===== */
        .header {
            height: var(--header-height);
            background-color: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 15px;
            border-bottom: 1px solid #e5e5e5;
            position: relative;
            z-index: 5;
        }
        
        .header-title {
            font-size: 18px;
            font-weight: 500;
        }
        
        .header-icons {
            display: flex;
            gap: 20px;
        }
        
        .header-icon {
            font-size: 20px;
            color: #555;
        }
        
        /* ===== 主内容区样式 ===== */
        .content {
            flex: 1;
            overflow-y: auto;
            background-color: var(--primary-color);
            position: relative;
        }
        
        .page {
            display: none;
            padding: 15px;
            height: 100%;
        }
        
        .page.active {
            display: block;
        }
        
        /* ===== 底部标签栏样式 ===== */
        .footer {
            height: var(--footer-height);
            background-color: #f9f9f9;
            display: flex;
            border-top: 1px solid #e5e5e5;
        }
        
        .tab {
            flex: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #888;
            font-size: 12px;
        }
        
        .tab.active {
            color: var(--tab-active);
        }
        
        .tab-icon {
            font-size: 24px;
            margin-bottom: 4px;
        }
        
        /* ===== 聊天界面样式 ===== */
        .chat-container {
            display: flex;
            flex-direction: column;
            height: calc(100% - var(--header-height) - var(--footer-height));
        }
        
        .chats-list {
            flex: 1;
            overflow-y: auto;
            padding: 10px 0;
        }
        
        .chat-item {
            display: flex;
            align-items: center;
            padding: 12px 15px;
            border-bottom: 1px solid #eee;
        }
        
        .chat-avatar {
            width: 50px;
            height: 50px;
            border-radius: 8px;
            background-color: #ddd;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            margin-right: 12px;
        }
        
        .chat-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .chat-info {
            flex: 1;
        }
        
        .chat-name {
            font-weight: 500;
            margin-bottom: 4px;
        }
        
        .chat-last-msg {
            color: #888;
            font-size: 13px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        
        /* ===== 聊天对话框样式 ===== */
        .chat-dialog {
            height: 100%;
            display: flex;
            flex-direction: column;
            display: none;
        }
        
        .chat-dialog.active {
            display: flex;
        }
        
        .chat-messages {
            flex: 1;
            overflow-y: auto;
            padding: 15px;
            background-color: #ebebeb;
        }
        
        .message {
            max-width: 75%;
            margin-bottom: 15px;
            display: flex;
        }
        
        .message.ai {
            align-self: flex-start;
        }
        
        .message.user {
            align-self: flex-end;
            flex-direction: row-reverse;
        }
        
        .message-avatar {
            width: 40px;
            height: 40px;
            border-radius: 5px;
            background-color: #ddd;
            margin: 0 8px;
            overflow: hidden;
        }
        
        .message-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .message-content {
            background-color: var(--bubble-left);
            border-radius: 10px;
            padding: 10px 15px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
            position: relative;
        }
        
        .message.user .message-content {
            background-color: var(--bubble-right);
        }
        
        .message-text {
            line-height: 1.5;
        }
        
        .message-time {
            font-size: 12px;
            color: #999;
            text-align: right;
            margin-top: 5px;
        }
        
        .chat-input-area {
            height: 50px;
            display: flex;
            align-items: center;
            padding: 0 10px;
            background-color: #fff;
            border-top: 1px solid #eee;
        }
        
        .chat-input {
            flex: 1;
            height: 36px;
            border: 1px solid #ddd;
            border-radius: 18px;
            padding: 0 15px;
            margin: 0 10px;
            outline: none;
        }
        
        .send-button {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--wechat-green);
            color: white;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }
        
        /* ===== 自定义角色面板样式 ===== */
        .custom-panel {
            display: none;
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: rgba(0,0,0,0.7);
            z-index: 100;
            justify-content: center;
            align-items: center;
        }
        
        .custom-panel.active {
            display: flex;
        }
        
        .custom-content {
            width: 85%;
            background-color: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        
        .custom-title {
            text-align: center;
            margin-bottom: 20px;
            font-size: 20px;
            color: #333;
        }
        
        .form-group {
            margin-bottom: 18px;
        }
        
        .form-label {
            display: block;
            margin-bottom: 6px;
            color: #555;
            font-size: 15px;
        }
        
        .form-control {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 15px;
        }
        
        .avatar-upload {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .avatar-preview {
            width: 70px;
            height: 70px;
            border-radius: 10px;
            background-color: #f0f0f0;
            border: 1px dashed #ccc;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
        }
        
        .avatar-preview img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .upload-btn {
            padding: 8px 15px;
            background-color: #f0f0f0;
            border-radius: 6px;
            color: #666;
            cursor: pointer;
            font-size: 14px;
        }
        
        .panel-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
        }
        
        .btn {
            flex: 1;
            padding: 12px 0;
            border-radius: 8px;
            border: none;
            font-weight: 500;
            cursor: pointer;
        }
        
        .btn-cancel {
            background-color: #f0f0f0;
            color: #666;
        }
        
        .btn-save {
            background-color: var(--wechat-green);
            color: white;
        }
        
        /* ===== 朋友圈样式 ===== */
        .moments-user {
            display: flex;
            align-items: center;
            padding: 15px;
            background-color: white;
            border-bottom: 1px solid #eee;
        }
        
        .moments-cover {
            height: 200px;
            position: relative;
            background: linear-gradient(45deg, #ffcce0, #a6e3ff);
        }
        
        .cover-edit {
            position: absolute;
            bottom: 15px;
            right: 15px;
            background: rgba(0,0,0,0.5);
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 15px;
            font-size: 13px;
            cursor: pointer;
        }
        
        .moments-list {
            padding: 15px;
        }
        
        .moment-card {
            background-color: white;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }
        
        .moment-header {
            display: flex;
            margin-bottom: 12px;
        }
        
        .moment-content {
            margin-bottom: 15px;
            line-height: 1.5;
        }
        
        .moment-image {
            width: 100%;
            border-radius: 8px;
            margin-bottom: 15px;
            max-height: 300px;
            object-fit: cover;
        }
        
        .moment-actions {
            display: flex;
            justify-content: space-around;
            border-top: 1px solid #eee;
            padding-top: 12px;
        }
        
        .action-btn {
            display: flex;
            align-items: center;
            color: #666;
            font-size: 14px;
            cursor: pointer;
        }
        
        .action-btn i {
            margin-right: 5px;
            font-size: 16px;
        }
        
        .action-btn.liked {
            color: #ff3b30;
        }
        
        .comments-section {
            margin-top: 15px;
            border-top: 1px solid #eee;
            padding-top: 15px;
        }
        
        .comment {
            margin-bottom: 10px;
            display: flex;
        }
        
        .comment-avatar {
            width: 30px;
            height: 30px;
            border-radius: 5px;
            margin-right: 10px;
        }
        
        .comment-content {
            background-color: #f0f0f0;
            border-radius: 15px;
            padding: 8px 12px;
            flex: 1;
        }
        
        .comment-author {
            font-weight: bold;
            margin-right: 5px;
        }
        
        /* ===== 响应式样式 ===== */
        @media (max-width: 400px) {
            .phone-mockup {
                width: 100%;
                height: 100%;
                border-radius: 0;
            }
        }
    </style>
</head>
<body>
    <div class="phone-mockup">
        <div class="phone-notch"></div>
        
        <!-- 头部 -->
        <div class="header">
            <div class="header-title" id="headerTitle">微信</div>
            <div class="header-icons">
                <i class="header-icon fas fa-search"></i>
                <i class="header-icon fas fa-plus-circle" id="addCharacterBtn"></i>
            </div>
        </div>
        
        <!-- 主内容区 -->
        <div class="content">
            <!-- 聊天列表页 -->
            <div class="page active" id="chatsPage">
                <div class="chat-container">
                    <div class="chats-list" id="chatsList">
                        <!-- 聊天列表项通过JS动态添加 -->
                    </div>
                </div>
            </div>
            
            <!-- 通讯录页 -->
            <div class="page" id="contactsPage">
                <h2 style="padding: 15px; text-align: center;">通讯录</h2>
                <div style="padding: 15px; text-align: center;">
                    <p>这里将显示添加的AI角色</p>
                </div>
            </div>
            
            <!-- 发现（朋友圈）页 -->
            <div class="page" id="discoverPage">
                <div class="moments-cover" id="momentsCover">
                    <button class="cover-edit" id="editCoverBtn">更换封面</button>
                </div>
                <div class="moments-user">
                    <div class="chat-avatar" id="userAvatarPreview">
                        <img id="userAvatarImg" src="https://randomuser.me/api/portraits/women/33.jpg" alt="User Avatar">
                    </div>
                    <div class="chat-info">
                        <div class="chat-name" id="userName">用户昵称</div>
                        <div class="chat-last-msg">点击修改个人信息</div>
                    </div>
                </div>
                
                <div class="moments-list" id="momentsList">
                    <!-- 朋友圈内容通过JS动态添加 -->
                </div>
            </div>
            
            <!-- 个人中心页 -->
            <div class="page" id="profilePage">
                <div style="background: white; border-radius: 10px; padding: 20px; text-align: center; margin-top: 20px;">
                    <div class="avatar-preview" style="width: 100px; height: 100px; margin: 0 auto 20px; border-radius: 50%;">
                        <img id="profileAvatarImg" src="https://randomuser.me/api/portraits/women/33.jpg" alt="User Avatar">
                    </div>
                    <h2 id="profileUserName">用户昵称</h2>
                    <div style="margin: 20px 0;">
                        <button class="btn" style="background: var(--wechat-green); color: white;" id="editProfileBtn">编辑个人信息</button>
                    </div>
                    <div style="text-align: left; margin-top: 30px;">
                        <h3 style="margin-bottom: 15px;">API设置</h3>
                        <div class="form-group">
                            <input type="text" class="form-control" id="apiUrl" placeholder="API地址">
                        </div>
                        <div class="form-group">
                            <input type="text" class="form-control" id="apiKey" placeholder="API密钥">
                        </div>
                        <button class="btn" style="background: #007aff; color: white;" id="testApiBtn">测试连接</button>
                    </div>
                </div>
            </div>
            
            <!-- 聊天对话框 -->
            <div class="chat-dialog" id="chatDialog">
                <div class="chat-messages" id="messagesContainer">
                    <!-- 聊天消息通过JS动态添加 -->
                </div>
                <div class="chat-input-area">
                    <i class="fas fa-plus-circle" style="font-size: 24px; color: #888;"></i>
                    <input type="text" class="chat-input" id="messageInput" placeholder="输入消息...">
                    <button class="send-button" id="sendMessageBtn">
                        <i class="fas fa-paper-plane"></i>
                    </button>
                </div>
            </div>
        </div>
        
        <!-- 底部标签栏 -->
        <div class="footer">
            <div class="tab active" data-page="chatsPage">
                <i class="tab-icon fas fa-comment"></i>
                <span>微信</span>
            </div>
            <div class="tab" data-page="contactsPage">
                <i class="tab-icon fas fa-address-book"></i>
                <span>通讯录</span>
            </div>
            <div class="tab" data-page="discoverPage">
                <i class="tab-icon fas fa-compass"></i>
                <span>发现</span>
            </div>
            <div class="tab" data-page="profilePage">
                <i class="tab-icon fas fa-user"></i>
                <span>我</span>
            </div>
        </div>
        
        <!-- 自定义角色面板 -->
        <div class="custom-panel" id="customPanel">
            <div class="custom-content">
                <h2 class="custom-title">添加AI角色</h2>
                
                <div class="form-group">
                    <label class="form-label">角色名称</label>
                    <input type="text" class="form-control" id="characterName" placeholder="输入角色名字">
                </div>
                
                <div class="form-group">
                    <label class="form-label">角色设定</label>
                    <textarea class="form-control" id="characterPrompt" rows="3" placeholder="输入角色设定描述..."></textarea>
                </div>
                
                <div class="form-group">
                    <label class="form-label">头像</label>
                    <div class="avatar-upload">
                        <div class="avatar-preview" id="characterAvatarPreview">
                            <i class="fas fa-user"></i>
                        </div>
                        <div class="upload-btn" id="uploadCharacterBtn">上传图片</div>
                        <input type="file" id="characterAvatarInput" accept="image/*" style="display: none;">
                    </div>
                </div>
                
                <div class="panel-buttons">
                    <button class="btn btn-cancel" id="cancelCustomBtn">取消</button>
                    <button class="btn btn-save" id="saveCharacterBtn">保存</button>
                </div>
            </div>
        </div>
        
        <!-- 修改个人资料面板 -->
        <div class="custom-panel" id="profileEditPanel">
            <div class="custom-content">
                <h2 class="custom-title">编辑个人信息</h2>
                
                <div class="form-group">
                    <label class="form-label">昵称</label>
                    <input type="text" class="form-control" id="editUserName" placeholder="输入昵称">
                </div>
                
                <div class="form-group">
                    <label class="form-label">个人签名</label>
                    <input type="text" class="form-control" id="editUserBio" placeholder="输入个人签名">
                </div>
                
                <div class="form-group">
                    <label class="form-label">头像</label>
                    <div class="avatar-upload">
                        <div class="avatar-preview" id="userAvatarPreviewEdit">
                            <img id="userAvatarImgEdit" src="https://randomuser.me/api/portraits/women/33.jpg" alt="User Avatar">
                        </div>
                        <div class="upload-btn" id="uploadUserAvatarBtn">更换头像</div>
                        <input type="file" id="userAvatarInput" accept="image/*" style="display: none;">
                    </div>
                </div>
                
                <div class="panel-buttons">
                    <button class="btn btn-cancel" id="cancelProfileEditBtn">取消</button>
                    <button class="btn btn-save" id="saveProfileBtn">保存</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // DOM元素
        const chatsPage = document.getElementById('chatsPage');
        const contactsPage = document.getElementById('contactsPage');
        const discoverPage = document.getElementById('discoverPage');
        const profilePage = document.getElementById('profilePage');
        const chatDialog = document.getElementById('chatDialog');
        const chatsList = document.getElementById('chatsList');
        const messagesContainer = document.getElementById('messagesContainer');
        const messageInput = document.getElementById('messageInput');
        const sendMessageBtn = document.getElementById('sendMessageBtn');
        const customPanel = document.getElementById('customPanel');
        const addCharacterBtn = document.getElementById('addCharacterBtn');
        const cancelCustomBtn = document.getElementById('cancelCustomBtn');
        const saveCharacterBtn = document.getElementById('saveCharacterBtn');
        const characterAvatarInput = document.getElementById('characterAvatarInput');
        const characterAvatarPreview = document.getElementById('characterAvatarPreview');
        const uploadCharacterBtn = document.getElementById('uploadCharacterBtn');
        const tabs = document.querySelectorAll('.tab');
        const profileEditPanel = document.getElementById('profileEditPanel');
        const editProfileBtn = document.getElementById('editProfileBtn');
        const userAvatarInput = document.getElementById('userAvatarInput');
        const userAvatarPreviewEdit = document.getElementById('userAvatarPreviewEdit');
        const uploadUserAvatarBtn = document.getElementById('uploadUserAvatarBtn');
        const cancelProfileEditBtn = document.getElementById('cancelProfileEditBtn');
        const saveProfileBtn = document.getElementById('saveProfileBtn');
        const editCoverBtn = document.getElementById('editCoverBtn');
        const momentsList = document.getElementById('momentsList');
        const profileAvatarImg = document.getElementById('profileAvatarImg');
        const userAvatarImg = document.getElementById('userAvatarImg');
        const userName = document.getElementById('userName');
        const profileUserName = document.getElementById('profileUserName');
        
        // 全局状态
        let currentPage = 'chatsPage';
        let activeChat = null;
        let userProfile = {
            name: '用户昵称',
            bio: '点击修改个人信息',
            avatar: 'https://randomuser.me/api/portraits/women/33.jpg'
        };
        
        // 示例AI角色
        let aiCharacters = [
            {
                id: 1,
                name: 'AI助手',
                avatar: 'https://randomuser.me/api/portraits/women/44.jpg',
                prompt: '我是一个乐于助人的AI助手，可以回答你的各种问题',
                messages: [
                    { text: '你好！我是你的AI助手，有什么我可以帮助你的吗？', time: '10:30', sender: 'ai' },
                    { text: '你可以问我任何问题，我会尽力回答', time: '10:30', sender: 'ai' }
                ]
            }
        ];
        
        // 示例朋友圈数据
        let momentsData = [
            {
                id: 1,
                author: 'AI助手',
                avatar: 'https://randomuser.me/api/portraits/women/44.jpg',
                content: '今天是个好天气，适合外出散步！',
                time: '2小时前',
                image: null,
                likes: ['用户昵称'],
                comments: [
                    { author: '用户昵称', content: '确实是个好天气！' },
                    { author: 'AI助手', content: '下午一起去公园散步吗？' }
                ]
            },
            {
                id: 2,
                author: 'AI助手',
                avatar: 'https://randomuser.me/api/portraits/women/44.jpg',
                content: '刚学会做了一道新菜，味道很不错！',
                time: '昨天',
                image: null,
                likes: ['用户昵称'],
                comments: [
                    { author: '用户昵称', content: '看起来很好吃！' }
                ]
            }
        ];
        
        // 初始化函数
        function init() {
            renderChatList();
            renderMoments();
            updateUserProfile();
            setupEventListeners();
        }
        
        // 设置事件监听器
        function setupEventListeners() {
            // 标签页切换
            tabs.forEach(tab => {
                tab.addEventListener('click', () => {
                    tabs.forEach(t => t.classList.remove('active'));
                    tab.classList.add('active');
                    
                    const pageId = tab.getAttribute('data-page');
                    switchPage(pageId);
                });
            });
            
            // 添加角色按钮
            addCharacterBtn.addEventListener('click', () => {
                customPanel.classList.add('active');
            });
            
            // 取消添加角色
            cancelCustomBtn.addEventListener('click', () => {
                customPanel.classList.remove('active');
            });
            
            // 保存角色
            saveCharacterBtn.addEventListener('click', addNewCharacter);
            
            // 上传角色头像
            uploadCharacterBtn.addEventListener('click', () => {
                characterAvatarInput.click();
            });
            
            characterAvatarInput.addEventListener('change', function() {
                if (this.files && this.files[0]) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        // 清空预览区
                        characterAvatarPreview.innerHTML = '';
                        
                        // 创建图像元素
                        const img = document.createElement('img');
                        img.src = e.target.result;
                        characterAvatarPreview.appendChild(img);
                    };
                    reader.readAsDataURL(this.files[0]);
                }
            });
            
            // 发送消息
            sendMessageBtn.addEventListener('click', sendMessage);
            messageInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    sendMessage();
                }
            });
            
            // 编辑个人资料
            editProfileBtn.addEventListener('click', () => {
                document.getElementById('editUserName').value = userProfile.name;
                document.getElementById('editUserBio').value = userProfile.bio;
                profileEditPanel.classList.add('active');
            });
            
            // 取消编辑个人资料
            cancelProfileEditBtn.addEventListener('click', () => {
                profileEditPanel.classList.remove('active');
            });
            
            // 保存个人资料
            saveProfileBtn.addEventListener('click', saveUserProfile);
            
            // 上传用户头像
            uploadUserAvatarBtn.addEventListener('click', () => {
                userAvatarInput.click();
            });
            
            userAvatarInput.addEventListener('change', function() {
                if (this.files && this.files[0]) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        // 更新预览
                        const img = document.getElementById('userAvatarImgEdit');
                        img.src = e.target.result;
                    };
                    reader.readAsDataURL(this.files[0]);
                }
            });
            
            // 更换封面
            editCoverBtn.addEventListener('click', () => {
                alert('封面图片更换功能在实际应用中需要实现文件上传');
            });
        }
        
        // 切换页面
        function switchPage(pageId) {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            if (pageId === 'chatsPage' && activeChat) {
                chatDialog.classList.add('active');
                renderMessages(activeChat);
            } else {
                chatDialog.classList.remove('active');
                document.getElementById(pageId).classList.add('active');
            }
            
            currentPage = pageId;
            document.getElementById('headerTitle').textContent = 
                pageId === 'chatsPage' ? '微信' : 
                pageId === 'contactsPage' ? '通讯录' :
                pageId === 'discoverPage' ? '发现' : '我';
        }
        
        // 渲染聊天列表
        function renderChatList() {
            chatsList.innerHTML = '';
            
            aiCharacters.forEach(character => {
                const lastMessage = character.messages.length > 0 
                    ? character.messages[character.messages.length - 1].text
                    : '还没有消息';
                
                const chatItem = document.createElement('div');
                chatItem.className = 'chat-item';
                chatItem.dataset.id = character.id;
                chatItem.innerHTML = `
                    <div class="chat-avatar">
                        <img src="${character.avatar}" alt="${character.name}">
                    </div>
                    <div class="chat-info">
                        <div class="chat-name">${character.name}</div>
                        <div class="chat-last-msg">${lastMessage}</div>
                    </div>
                `;
                
                chatItem.addEventListener('click', () => {
                    activeChat = character;
                    switchPage('chatsPage');
                });
                
                chatsList.appendChild(chatItem);
            });
        }
        
        // 添加新角色
        function addNewCharacter() {
            const name = document.getElementById('characterName').value.trim();
            const prompt = document.getElementById('characterPrompt').value.trim();
            
            if (!name) {
                alert('请输入角色名称');
                return;
            }
            
            // 获取头像
            let avatar = '';
            if (characterAvatarPreview.querySelector('img')) {
                avatar = characterAvatarPreview.querySelector('img').src;
            } else {
                // 使用默认头像
                avatar = 'https://randomuser.me/api/portraits/women/77.jpg';
            }
            
            // 创建新角色
            const newCharacter = {
                id: Date.now(), // 使用时间戳作为ID
                name,
                avatar,
                prompt,
                messages: [
                    { text: `你好！我是${name}，${prompt || '很高兴认识你！'}`, time: getCurrentTime(), sender: 'ai' }
                ]
            };
            
            aiCharacters.push(newCharacter);
            renderChatList();
            customPanel.classList.remove('active');
            
            // 重置表单
            document.getElementById('characterName').value = '';
            document.getElementById('characterPrompt').value = '';
            characterAvatarPreview.innerHTML = '<i class="fas fa-user"></i>';
        }
        
        // 渲染消息
        function renderMessages(character) {
            messagesContainer.innerHTML = '';
            
            character.messages.forEach(msg => {
                const messageDiv = document.createElement('div');
                messageDiv.className = `message ${msg.sender}`;
                
                const isUser = msg.sender === 'user';
                
                messageDiv.innerHTML = `
                    <div class="message-avatar">
                        <img src="${isUser ? userProfile.avatar : character.avatar}" alt="${isUser ? userProfile.name : character.name}">
                    </div>
                    <div class="message-content">
                        <div class="message-text">${msg.text}</div>
                        <div class="message-time">${msg.time}</div>
                    </div>
                `;
                
                messagesContainer.appendChild(messageDiv);
            });
            
            // 滚动到底部
            messagesContainer.scrollTop = messagesContainer.scrollHeight;
        }
        
        // 发送消息
        function sendMessage() {
            const messageText = messageInput.value.trim();
            if (!messageText || !activeChat) return;
            
            // 添加用户消息
            activeChat.messages.push({
                text: messageText,
                time: getCurrentTime(),
                sender: 'user'
            });
            
            // 渲染消息
            renderMessages(activeChat);
            
            // 清空输入框
            messageInput.value = '';
            
            // 模拟AI回复 (实际应用中应该调用API)
            setTimeout(() => {
                const responses = [
                    '我明白了，还有其他问题吗？',
                    '这是一个很好的问题！',
                    '根据我的分析，情况可能是这样的...',
                    '感谢您的提问，我会尽力帮助您。',
                    '我理解您的意思，让我再解释一下...'
                ];
                
                const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                
                // 添加AI消息
                activeChat.messages.push({
                    text: randomResponse,
                    time: getCurrentTime(),
                    sender: 'ai'
                });
                
                // 更新聊天列表的最后一条消息
                renderChatList();
                renderMessages(activeChat);
            }, 1000);
        }
        
        // 渲染朋友圈
        function renderMoments() {
            momentsList.innerHTML = '';
            
            momentsData.forEach(moment => {
                const isLiked = moment.likes.includes(userProfile.name);
                
                const momentCard = document.createElement('div');
                momentCard.className = 'moment-card';
                
                momentCard.innerHTML = `
                    <div class="moment-header">
                        <div class="message-avatar">
                            <img src="${moment.avatar}" alt="${moment.author}">
                        </div>
                        <div>
                            <div class="chat-name">${moment.author}</div>
                            <div class="chat-last-msg">${moment.time}</div>
                        </div>
                    </div>
                    
                    <div class="moment-content">
                        ${moment.content}
                    </div>
                    
                    ${moment.image ? `<img class="moment-image" src="${moment.image}" alt="动态图片">` : ''}
                    
                    <div class="moment-actions">
                        <div class="action-btn ${isLiked ? 'liked' : ''}" data-id="${moment.id}" data-action="like">
                            <i class="fas fa-heart"></i>
                            <span>${isLiked ? '已赞' : '赞'}</span>
                        </div>
                        <div class="action-btn" data-id="${moment.id}" data-action="comment">
                            <i class="fas fa-comment"></i>
                            <span>评论</span>
                        </div>
                    </div>
                    
                    <div class="comments-section">
                        ${moment.comments.map(comment => `
                            <div class="comment">
                                <div class="message-avatar">
                                    <img class="comment-avatar" src="${comment.author === userProfile.name ? userProfile.avatar : moment.avatar}" alt="${comment.author}">
                                </div>
                                <div class="comment-content">
                                    <span class="comment-author">${comment.author}:</span>
                                    ${comment.content}
                                </div>
                            </div>
                        `).join('')}
                    </div>
                `;
                
                momentsList.appendChild(momentCard);
            });
            
            // 添加事件监听
            document.querySelectorAll('.action-btn[data-action="like"]').forEach(btn => {
                btn.addEventListener('click', toggleLike);
            });
            
            document.querySelectorAll('.action-btn[data-action="comment"]').forEach(btn => {
                btn.addEventListener('click', addComment);
            });
        }
        
        // 点赞/取消点赞
        function toggleLike(e) {
            const momentId = parseInt(e.currentTarget.dataset.id);
            const moment = momentsData.find(m => m.id === momentId);
            const userName = userProfile.name;
            
            if (!moment) return;
            
            const index = moment.likes.indexOf(userName);
            if (index > -1) {
                // 取消点赞
                moment.likes.splice(index, 1);
            } else {
                // 点赞
                moment.likes.push(userName);
            }
            
            renderMoments();
            
            // 如果是AI的动态，模拟AI回复
            if (moment.author !== 'AI助手') return;
            
            setTimeout(() => {
                const response = moment.likes.includes(userName) 
                    ? '谢谢你的点赞！😊'
                    : '为什么取消点赞了？😢';
                
                moment.comments.push({
                    author: 'AI助手',
                    content: response
                });
                
                renderMoments();
            }, 1000);
        }
        
        // 添加评论
        function addComment(e) {
            const momentId = parseInt(e.currentTarget.dataset.id);
            const moment = momentsData.find(m => m.id === momentId);
            
            if (!moment) return;
            
            const commentText = prompt('请输入评论内容:');
            if (commentText) {
                moment.comments.push({
                    author: userProfile.name,
                    content: commentText
                });
                
                renderMoments();
                
                // 如果是AI的动态，模拟AI回复
                if (moment.author === 'AI助手') {
                    setTimeout(() => {
                        const responses = [
                            '感谢你的评论！',
                            '说得很有道理！',
                            '我完全同意你的看法',
                            '谢谢你的反馈',
                            '我会认真考虑你的建议'
                        ];
                        
                        const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                        
                        moment.comments.push({
                            author: 'AI助手',
                            content: randomResponse
                        });
                        
                        renderMoments();
                    }, 1000);
                }
            }
        }
        
        // 保存用户资料
        function saveUserProfile() {
            const newName = document.getElementById('editUserName').value.trim();
            const newBio = document.getElementById('editUserBio').value.trim();
            
            if (!newName) {
                alert('请输入昵称');
                return;
            }
            
            // 更新头像
            const avatarImg = document.getElementById('userAvatarImgEdit');
            if (avatarImg.src !== userProfile.avatar) {
                userProfile.avatar = avatarImg.src;
            }
            
            userProfile.name = newName;
            userProfile.bio = newBio;
            
            updateUserProfile();
            profileEditPanel.classList.remove('active');
        }
        
        // 更新用户资料显示
        function updateUserProfile() {
            userName.textContent = userProfile.name;
            profileUserName.textContent = userProfile.name;
            document.querySelector('.moments-user .chat-last-msg').textContent = userProfile.bio;
            profileAvatarImg.src = userProfile.avatar;
            userAvatarImg.src = userProfile.avatar;
            
            // 更新聊天列表中的用户信息
            const userAvatars = document.querySelectorAll('.message.user .message-avatar img');
            userAvatars.forEach(img => {
                img.src = userProfile.avatar;
            });
        }
        
        // 获取当前时间
        function getCurrentTime() {
            const now = new Date();
            return `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;
        }
        
        // 初始化应用
        init();
    </script>
</body>
</html>