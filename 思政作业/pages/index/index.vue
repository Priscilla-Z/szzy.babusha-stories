<template>
	<view class="container">
		<!-- 导航栏 -->
		<view class="navbar">
			<view v-for="(item, index) in navList" :key="index"
				:class="['nav-item', currentTab === index ? 'active' : '']" @click="switchTab(index)">
				{{ item }}
			</view>
		</view>

		<!-- 首页 -->
		<view v-if="currentTab === 0" class="page home-page">
			<view class="hero-section">
				<view class="hero-title">八步沙林场三代治沙</view>
				<view class="hero-subtitle">荒漠变绿洲的生态奇迹</view>
			</view>

			<view class="content-section">
				<view class="section-title">治沙事迹一览</view>
				<view class="intro-content">
					<p>八步沙林场位于甘肃省古浪县，三代治沙人用40余年时间，在荒漠中筑起了一道绿色长城，创造了令人震撼的生态治理奇迹。他们扎根荒漠，十年如一日，将自己的青春年华无悔地奉献给了治沙造林事业，谱写了“沙海变花海，沙漠变绿洲，黄沙变黄金”的绿色颂歌。

</p>
					<p>从第一代治沙人的艰难起步，到第二代的技术创新，再到第三代的科学治沙，八步沙的故事是中国人民艰苦奋斗、建设美丽中国的生动写照。</p>
				</view>

				<view class="stats-grid">
					<view class="stat-item">
						<view class="stat-number">40+</view>
						<view class="stat-label">年治沙历程</view>
					</view>
					<view class="stat-item">
						<view class="stat-number">30+</view>
						<view class="stat-label">万亩林地</view>
					</view>
					<view class="stat-item">
						<view class="stat-number">3</view>
						<view class="stat-label">代治沙人</view>
					</view>
				</view>
			</view>
			<view class="container">
			    <view class="sand-story-section">
			      <view class="story-title" @tap="toggleStory(1)">
			        <text class="title-text">第一代治沙</text>
			        <text class="icon" :class="{'rotate': activeStory === 1}">▼</text>
			      </view>
			      <view class="story-content" :class="{'active': activeStory === 1}">
			        <text class="story-paragraph">第一代治沙人主要依靠人工方式进行沙漠治理。在20世纪80年代，面对日益严重的沙漠化问题，治沙先驱们开始了艰苦卓绝的治沙工作。</text>
			        
			        <text class="story-paragraph">八步沙林场第一代治沙人包括郭朝明、贺发林、石满、罗元奎、程海、张润元6位村民。他们在20世纪80年代初，义无反顾地挺进八步沙，以联产承包形式组建集体林场，承包治理流沙。
					最初，六老汉并没有一个具体的治沙计划。靠着一头毛驴、一辆架子车、一个大水桶和几把铁锨就开始了治沙造林。治沙之初，没有资金，也没有经验，他们就用“一锨沙、一棵树”的土办法造林。
					第一年他们治理了1万亩沙地。没想到的是，几场大风刮过，很多树苗被黄沙埋掉，成活率连30%都不到。经过反复摸索，他们探索出了“一棵树、一把草，压住沙子防风掏”的治沙方法。
					转眼到了第四个年头，功夫不负有心人。那一年春天，天上雨水多，种下的树苗子大部分成活了。“望着一棵棵亲手栽种的花棒、梭梭长出了芽，我们很高兴，受的苦总算有了回报！” 张润元说道。
					</text>
			        
			        <view class="highlight">
			          <text class="highlight-text">主要贡献：他们的治沙经验为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙开辟出了一条新的希望之路。</text>
			        </view>
			        
			        <text class="story-paragraph">第一代治沙人的工作条件极其艰苦，缺乏现代化的工具和设备，但他们凭借着坚韧不拔的意志，为中国的沙漠治理奠定了坚实基础。</text>
			      </view>
			    </view>
			    
			    <view class="sand-story-section">
			      <view class="story-title" @tap="toggleStory(2)">
			        <text class="title-text">第二代治沙</text>
			        <text class="icon" :class="{'rotate': activeStory === 2}">▼</text>
			      </view>
			      <view class="story-content" :class="{'active': activeStory === 2}">
			        <text class="story-paragraph">第二代治沙工作全面始于21世纪初，这一时期的治沙工作开始引入劳动设备。治沙人不再仅仅依靠人力，而是开始使用农用车、摩托车等交通工具进行运输等工作。</text>
			        
			        <text class="story-paragraph">他们，以防沙治沙为主攻方向，不断加强荒漠化和沙化综合防治。
					在植物选择上，第二代治沙人引入了更多适合当地环境的树种和草种，如梭梭、花棒等。同时，他们开始尝试不同的治沙技术，如草方格沙障、黏土沙障等，这些技术大大提高了治沙效率。
					</text>
			        
			        <view class="highlight">
			          <text class="highlight-text">技术创新：草方格沙障技术的广泛应用，使固沙效果提高了数倍，这一技术后来成为沙漠治理的标志性方法。</text>
			        </view>
			        
			        <text class="story-paragraph">第二代治沙人还开始注重生态系统的整体恢复，不仅种植固沙植物，还尝试引入适合沙漠环境的动物，逐步恢复沙漠生态系统的完整性。</text>
			      </view>
			    </view>
			    
			    <view class="sand-story-section">
			      <view class="story-title" @tap="toggleStory(3)">
			        <text class="title-text">第三代治沙</text>
			        <text class="icon" :class="{'rotate': activeStory === 3}">▼</text>
			      </view>
			      <view class="story-content" :class="{'active': activeStory === 3}">
			        <text class="story-paragraph">2016年冬,郭玺决定返乡开始种树治沙,八步沙林场迎来了第三代治沙人。第三代治沙工作更加注重科技创新和可持续发展。</text>
			        
			        <text class="story-paragraph">第三代治沙强调"山水林田湖草沙"一体化治理理念，不再将治沙视为孤立的工作，而是将其纳入整个生态系统修复的框架中。治沙人开始探索沙漠资源的可持续利用，如发展沙产业、沙漠旅游等,提振林场经济效益。
			        在继承传统治沙方式的基础上，郭玺大胆引用新技术，采用机械治沙、网络治沙等方式，让各种新型机械设备在治沙造林一线大显身手，向更大的荒漠进军。在郭玺的推动下，八步沙林场与周边农户合作修建养鸡场，并注册“八步沙溜达鸡”商标，目前年出栏量超1万只。
					  八步沙林场还在古浪县黄花滩移民区流转沙化土地，建成梭梭嫁接肉苁蓉基地，开辟了多元化、可持续发展的防沙治沙道路；此外
                      还有一座50万立方米容量的蓄水池正在建设。建成后，蓄水池管道将直达林场，并采用先进的滴灌方式，林木成活率将大幅提高郭玺眼中，未来的八步沙不再是单纯的防风治沙造林，而是要“在治沙中致富、在致富中治沙”。
					如今，林场成立了机械管护队，引入手扶式沙障机、运水车等大型设备，有效加快防沙治沙进度、提升工程质量。</text>
			        <view class="highlight">
			          <text class="highlight-text">整体生态经济格局建设：强调"山水林田湖草沙"一体化治理理念,让八步沙林场设备支撑更雄厚、技术理念更先进、绿色家底更加充实。</text>
			        </view>
			        <text class="story-paragraph">郭玺深挖八步沙林区优势，将压沙造林与沙产业发展相融合，积极发展林下经济，探索出“公司+基地+农户”的经营模式。同时,中国的治沙经验也开始走向世界，为全球沙漠治理贡献中国智慧。</text>
			      </view>
			    </view>
			</view>
		</view>
	



		<!-- 治沙英雄 -->
		<view v-if="currentTab === 1" class="page heroes-page">
			<view class="section-title">治沙英雄谱</view>
			<scroll-view class="heroes-scroll" scroll-y>
				<view class="heroes-grid">
					<view v-for="(hero, index) in heroes" :key="index" class="hero-card" @click="showHeroDetail(hero)">
						<image :src="hero.avatar" class="hero-avatar" mode="aspectFill"></image>
						<view class="hero-info">
							<view class="hero-name">{{ hero.name }}</view>
							<view class="hero-title">{{ hero.title }}</view>
							<view class="hero-desc">{{ hero.desc }}</view>
						</view>
					</view>
				</view>
			</scroll-view>
		</view>

		<!-- 时间线 -->
		<view v-if="currentTab === 2" class="page timeline-page">
			<view class="section-title">治沙时间线</view>
			<view class="timeline">
				<view v-for="(event, index) in timeline" :key="index" class="timeline-item"
					:class="{'left': index % 2 === 0, 'right': index % 2 === 1}">
					<view class="timeline-content">
						<view class="timeline-year">{{ event.year }}</view>
						<view class="timeline-event">{{ event.event }}</view>
					</view>
				</view>
			</view>
		</view>
		
		<!-- 留言板页面 -->
		<view v-if="currentTab === 3" class="page-content">
         <view class="container">
            <!-- 头部 -->
            <view class="header">
              <view class="logo">
                <text class="icon">💬</text>
                <text class="title">快与我们分享你在生态保护行动中的奇妙之旅吧！</text>
              </view>
              <view class="user-info">
                <!-- 未登录状态 -->
                <view v-if="!isLoggedIn" class="guest-info">
                  <text>欢迎访问留言板！</text>
                  <button class="login-btn" @tap="showLoginModal">登录/注册</button>
                </view>
                <!-- 已登录状态 -->
                <view v-else class="logged-user-info">
                  <view class="avatar">{{ currentUser.username.charAt(0).toUpperCase() }}</view>
                  <view class="user-details">
                    <text class="username">{{ currentUser.username }}</text>
                    <text v-if="currentUser.isAdmin" class="admin-badge">管理员</text>
                  </view>
                  <button class="logout-btn" @tap="logout">退出</button>
                </view>
              </view>
            </view>
			<!-- 主要内容区域 -->
			<view class="main-content">
			    <!-- 留言输入区域 -->
			    <view class="message-input-area">
			      <view v-if="!isLoggedIn" class="login-prompt">
			        <text>登录后即可发布留言</text>
			        <button class="prompt-login-btn" @tap="showLoginModal">立即登录/注册</button>
			      </view>
			      <textarea 
			        v-model="newMessage" 
			        class="message-textarea" 
			        placeholder="请输入您的留言..." 
			        :disabled="!isLoggedIn"
			      ></textarea>
			      <button class="submit-btn" @tap="addMessage" :disabled="!isLoggedIn">发布留言</button>
			</view>
			        
			    <!-- 留言列表 -->
			<view class="messages-container">
			      <view class="messages-title">留言列表</view>
			      <view class="messages-list">
			        <view v-for="(message, index) in messages" :key="index" class="message-item">
			          <view class="message-header">
			            <view class="message-user">
			              <text>{{ message.username }}</text>
			              <text v-if="message.isAdmin" class="admin-badge">管理员</text>
			            </view>
			            <text class="message-time">{{ message.time }}</text>
			          </view>
			          <view class="message-content">{{ message.content }}</view>
			          <view v-if="isLoggedIn && (currentUser.isAdmin || currentUser.username === message.username)" 
			                class="message-actions">
			            <button class="delete-btn" @tap="deleteMessage(index)">删除</button>
			          </view>
			        </view>
			      </view>
			    </view>
			</view>
			        
			  <!-- 登录模态框 -->
			<view v-if="showModal" class="modal-mask" @tap="hideLoginModal">
			    <view class="modal-content" @tap.stop>
			      <view class="modal-header">
			        <text class="modal-title">手机号验证码登录</text>
			        <text class="close-btn" @tap="hideLoginModal">×</text>
	        </view>
			      
			<view class="alert-message" :class="alertType" v-if="alertMessage">
			        {{ alertMessage }}
			</view>
			      
			<view class="form-group">
			        <text class="form-label">手机号</text>
			        <view class="input-with-icon">
			          <text class="input-icon">📱</text>
			          <input 
			            type="number" 
			            class="form-input" 
			            v-model="phone" 
			            placeholder="请输入手机号" 
			            maxlength="11"
			          />
			        </view>
			</view>
			      
			<view class="form-group">
			        <text class="form-label">验证码</text>
			        <view class="verify-code-group">
			          <view class="input-with-icon verify-input">
			            <text class="input-icon">🔒</text>
			            <input 
			              type="text" 
			              class="form-input" 
			              v-model="verifyCode" 
			              placeholder="请输入验证码" 
			              maxlength="6"
			            />
			          </view>
			          <button 
			            class="send-code-btn" 
			            @tap="sendVerifyCode" 
			            :disabled="countdown > 0"
			          >
			            {{ countdown > 0 ? `${countdown}秒后重试` : '发送验证码' }}
			          </button>
			        </view>
			</view>
			      
			      <button class="modal-login-btn" @tap="login">登录 / 注册</button>
			      
			      <view class="login-tips">
			        <text>提示：本网站验证码登录仅为模拟,没有后端接口,不会真的有验证码发送!
					点击“发送验证码”后会显示三秒,请注意查看~,</text>
			      </view>
			    </view>
			  </view>
			</view>
		</view>
        
            

		<!-- 关于我们 -->
		<view v-if="currentTab === 4" class="page about-page">
			<view class="section-title">关于网站</view>
			<view class="about-content">
				<view class="about-section">
					<view class="about-subtitle">开发目的</view>
					<p>本网站旨在通过展示八步沙林场三代治沙人的感人事迹，弘扬劳动精神、奋斗精神，引导青年一代关注生态建设，投身美丽中国建设。</p>
				</view>

				<view class="about-section">
					<view class="about-subtitle">开发者介绍</view>
					<p>本网站由高校学生以思政课学习任务为灵感而开发，希望通过数字化方式传播生态文明理念，目前仅做思政作业汇报展示使用。</p>
				</view>

				<view class="about-section">
					<view class="about-subtitle">互动问答</view>
					<view class="qa-item">
						<view class="question">Q: 为什么选择八步沙林场作为案例？</view>
						<view class="answer">A: 八步沙林场是中国特色生态治理的典范，体现了中国人民的智慧和毅力。</view>
					</view>
					<view class="qa-item">
						<view class="question">Q: 青年如何参与生态建设？</view>
						<view class="answer">A: 可以从身边小事做起，如节约资源、参与植树、宣传环保理念等,期待大家在留言区踊跃发言!</view>
					</view>
				</view>
			</view>
		</view>

		<!-- 英雄详情弹窗 -->
		<view v-if="showDetail" class="modal" @click="closeDetail">
			<view class="modal-content" @click.stop>
				<view class="modal-header">
					<view class="modal-title">{{ currentHero.name }}</view>
					<view class="modal-close" @click="closeDetail">×</view>
				</view>
				<view class="modal-body">
					<image :src="currentHero.avatar" class="modal-avatar"></image>
					<view class="hero-detail">
						<view class="detail-item">
							<strong>治沙年限：</strong>{{ currentHero.years }}
						</view>
						<view class="detail-item">
							<strong>主要贡献：</strong>{{ currentHero.contribution }}
						</view>
						<view class="detail-item">
							<strong>荣誉称号：</strong>{{ currentHero.honors }}
						</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				currentTab: 0,
				navList: ['首页', '治沙英雄', '治沙历程', '留言板', '关于'],
				newMessage: '',
				showDetail: false,
				currentHero: {},
				activeStory:0,
				heroes: [{
						name: '郭朝明',
						title: '第一代治沙人',
						desc: '八步沙治沙事业的开拓者',
						avatar: '/static/hero1.jpg',
						contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '贺发林',
						title: '第一代治沙人',
						desc: '八步沙治沙事业的开拓者',
						avatar: '/static/hero2.jpg',
						contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '石满',
						title: '第一代治沙人',
						desc: '八步沙治沙事业的开拓者',
						avatar: '/static/hero3.jpg',
						contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
					    name: '罗元奎',
					    title: '第一代治沙人',
					    desc: '八步沙治沙事业的开拓者',
					    avatar: '/static/hero4.jpg',
					    contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
					    honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '程海',
						title: '第一代治沙人',
						desc: '八步沙治沙事业的开拓者',
						avatar: '/static/hero5.jpg',
						contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '张润源',
						title: '第一代治沙人',
						desc: '八步沙治沙事业的开拓者',
						avatar: '/static/hero6.jpg',
						contribution: '为八步沙林场的后续发展奠定了坚实的基础，也为干旱荒漠区防沙治沙创出了一条典型的成功之路。',
						honors: '曾任八步沙林场场长；获时代楷模、陇人骄子、全省优秀共产党员等荣誉',
					},
					{
						name: '郭万刚',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero7.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '任八步沙林场场长,获时代楷模、陇人骄子、林业英雄、全国绿化奖章、全国优秀护林员、 甘肃省农村优秀人才等荣誉',
						
					},
					{
						name: '贺中强',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero8.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '任八步沙林场副厂长；获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '石银山',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero9.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '曾任八步沙林场副场长，获时代楷模、陇人骄子、最美武威人、全市优秀共产党员等荣誉',
					},
					{
						name: '罗兴全',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero10.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '程生学',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero11.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
					{
						name: '王志鹏',
						title: '第二代治沙人',
						desc: '技术创新推动者',
						avatar: '/static/hero12.jpg',
						contribution: '引进先进治沙技术，扩大治沙规模',
						honors: '获时代楷模、陇人骄子等荣誉',
					},
				    {
						name: '郭玺',
						title: '第三代治沙人',
						desc: '科学治沙引领者',
						avatar: '/static/hero14.jpg',
						contribution: '推动科学治沙，发展生态经济',
						honors: '获时代楷模、陇人骄子、“中国社会价值年度榜”年度生态环保人物、“百名最美生态环境志愿者”、第27届“甘肃青年五四奖章”、第九届“黄河母亲绿色卫士奖”等荣誉',
					},
				],
				
				timeline: [{
						year: '1981年',
						event: '六位老人开始在八步沙植树治沙'
					},
					{
						year: '1990年',
						event: '治沙面积突破5万亩'
					},
					{
						year: '2000年',
						event: '第二代治沙人接棒，技术创新'
					},
					{
						year: '2016年',
						event: '第三代治沙人引入科学治沙理念'
					},
					{
						year: '2020年',
						event: '治沙面积达25万亩，生态效益显著'
					},
					{
						year: '2024年',
						event: '治沙面积达30.63万亩，封育管护44.93万亩，栽植各类苗木7000多万株，修筑治沙道路100多公里，完成省道308线、316线、甘武铁路、营双高速等通道绿化200多公里。八步沙林场管护区林草植被覆盖率由治理前的不足3%提高到现在的70%以上'
					},
				],
				isLoggedIn: false,
				      showModal: false,
				      phone: '',
				      verifyCode: '',
				      countdown: 0,
				      alertMessage: '',
				      alertType: 'error',
				      newMessage: '',
				      currentUser: {
				        username: '',
				        phone: '',
				        isAdmin: false
				      },
				      messages: [],
				      // 已注册用户数据
				      registeredUsers: [
				        { username: 'Priscilla_Z', phone: '18050111346', isAdmin: true }
				      ],
				      // 验证码存储
				      verifyCodes: {}
			}	
		},
		
		onLoad() {
		    this.loadMessages()
            this.checkLoginStatus() // 添加这行
		    // 检查本地存储的登录状态
		    this.checkLoginStatus();
		    // 加载留言
		    this.loadMessages();
		},
		
		methods: {
			switchTab(index) {
				this.currentTab = index
			},
			showHeroDetail(hero) {
				this.currentHero = hero
				this.showDetail = true
			},
			closeDetail() {
				this.showDetail = false
			},
			addMessage() {
				if (this.newMessage.trim()) {
					const message = {
						content: this.newMessage,
						time: new Date().toLocaleString()
					}
					this.messages.unshift(message)
					this.newMessage = ''
					this.saveMessages()
				}
			},
			saveMessages() {
				uni.setStorageSync('babusha_messages', this.messages)
			},
			loadMessages() {
				this.messages = uni.getStorageSync('babusha_messages') || []
			},
			toggleStory(storyNum) {
			  
			  if (this.activeStory === storyNum) {
			    // 如果点击的是已展开的故事，则关闭
			    this.activeStory = 0;
			  } else {
			    // 否则展开点击的故事
			    this.activeStory = storyNum;
			  }
			}, 
			
			//用户登录板块
		  // 显示登录模态框
		    showLoginModal() {
		      this.showModal = true;
		      this.clearAlert();
		    },
		    
		    // 隐藏登录模态框
		    hideLoginModal() {
		      this.showModal = false;
		      this.clearAlert();
		    },
		    
		    // 发送验证码
		    sendVerifyCode() {
		      if (!this.phone) {
		        this.showAlert('请输入手机号', 'error');
		        return;
		      }
		      
		      if (!/^1[3-9]\d{9}$/.test(this.phone)) {
		        this.showAlert('请输入正确的手机号', 'error');
		        return;
		      }
		      
		      // 模拟发送验证码
		      const code = Math.floor(100000 + Math.random() * 900000).toString();
		      this.verifyCodes[this.phone] = {
		        code: code,
		        expires: Date.now() + 5 * 60 * 1000 // 5分钟过期
		      };
		      
		      // 开始倒计时
		      this.countdown = 60;
		      const timer = setInterval(() => {
		        this.countdown--;
		        if (this.countdown <= 0) {
		          clearInterval(timer);
		        }
		      }, 1000);
		      
		      this.showAlert(`验证码已发送至 ${this.phone}，验证码为：${code}（演示用途）`, 'success');
		    },
		    
		    // 登录/注册
		    login() {
		      if (!this.phone) {
		        this.showAlert('请输入手机号', 'error');
		        return;
		      }
		      
		      if (!this.verifyCode) {
		        this.showAlert('请输入验证码', 'error');
		        return;
		      }
		      
		      // 验证验证码
		      const storedCode = this.verifyCodes[this.phone];
		      if (!storedCode || storedCode.code !== this.verifyCode) {
		        this.showAlert('验证码错误', 'error');
		        return;
		      }
		      
		      if (Date.now() > storedCode.expires) {
		        this.showAlert('验证码已过期，请重新获取', 'error');
		        return;
		      }
		      
		      // 检查用户是否已存在
		      let user = this.registeredUsers.find(u => u.phone === this.phone);
		      
		      if (!user) {
		        // 新用户注册 - 生成唯一用户名
		        const baseUsername = '用户' + Math.floor(1000 + Math.random() * 9000);
		        let username = baseUsername;
		        let counter = 1;
		        
		        // 确保用户名唯一
		        while (this.registeredUsers.some(u => u.username === username)) {
		          username = baseUsername + '_' + counter;
		          counter++;
		        }
		        
		        // 检查是否是Priscilla_Z账号
		        const isAdmin = username === 'Priscilla_Z';
		        
		        user = {
		          username: username,
		          phone: this.phone,
		          isAdmin: isAdmin
		        };
		        
		        this.registeredUsers.push(user);
		        this.showAlert(`新用户注册成功！您的用户名为：${username}`, 'success');
		      } else {
		        this.showAlert(`欢迎回来，${user.username}！`, 'success');
		      }
		      
		      // 登录成功
		      this.currentUser = { ...user };
		      this.isLoggedIn = true;
		      
		      // 更新本地存储
		      this.saveLoginStatus();
		      
		      // 隐藏模态框
		      setTimeout(() => {
		        this.hideLoginModal();
		      }, 1500);
		    },
		    
		    // 退出登录
		    logout() {
		      this.isLoggedIn = false;
		      this.currentUser = {
		        username: '',
		        phone: '',
		        isAdmin: false
		      };
		      this.clearLoginStatus();
		      this.showAlert('您已成功退出登录', 'success');
		    },
		    
		    // 添加留言
		    addMessage() {
		      if (!this.newMessage.trim()) {
		        this.showAlert('请输入留言内容', 'error');
		        return;
		      }
		      
		      if (!this.isLoggedIn) {
		        this.showAlert('请先登录', 'error');
		        return;
		      }
		      
		      const newMsg = {
		        username: this.currentUser.username,
		        isAdmin: this.currentUser.isAdmin,
		        content: this.newMessage,
		        time: new Date().toLocaleString()
		      };
		      
		      this.messages.unshift(newMsg);
		      this.newMessage = '';
		      this.saveMessages();
		      this.showAlert('留言发布成功！', 'success');
		    },
		    
		    // 删除留言
		    deleteMessage(index) {
		      uni.showModal({
		        title: '确认删除',
		        content: '确定要删除这条留言吗？',
		        success: (res) => {
		          if (res.confirm) {
		            this.messages.splice(index, 1);
		            this.saveMessages();
		            this.showAlert('留言已删除', 'success');
		          }
		        }
		      });
		    },
		    
		    // 加载留言
		    loadMessages() {
		      try {
		        const messages = uni.getStorageSync('messages');
		        if (messages) {
		          this.messages = messages;
		        } else {
		          // 默认留言
		          this.messages = [
		            {
		              username: 'Priscilla_Z',
		              isAdmin: true,
		              content: '在这里可以尽情交流分享你的植树经历、环境保护小贴士等与生态保护相关的内容哦！',
		              time: new Date().toLocaleString()
		            }
		          ];
		        }
		      } catch (e) {
		        console.error('加载留言失败:', e);
		      }
		    },
		    
		    // 保存留言
		    saveMessages() {
		      try {
		        uni.setStorageSync('messages', this.messages);
		      } catch (e) {
		        console.error('保存留言失败:', e);
		      }
		    },
		    
		    // 检查登录状态
		    checkLoginStatus() {
		      try {
		        const userInfo = uni.getStorageSync('currentUser');
		        if (userInfo) {
		          this.currentUser = userInfo;
		          this.isLoggedIn = true;
		        }
		      } catch (e) {
		        console.error('检查登录状态失败:', e);
		      }
		    },
		    
		    // 保存登录状态
		    saveLoginStatus() {
		      try {
		        uni.setStorageSync('currentUser', this.currentUser);
		      } catch (e) {
		        console.error('保存登录状态失败:', e);
		      }
		    },
		    
		    // 清除登录状态
		    clearLoginStatus() {
		      try {
		        uni.removeStorageSync('currentUser');
		      } catch (e) {
		        console.error('清除登录状态失败:', e);
		      }
		    },
		    
		    // 显示提示信息
		    showAlert(message, type) {
		      this.alertMessage = message;
		      this.alertType = type;
		      
		      setTimeout(() => {
		        this.alertMessage = '';
		      }, 3000);
		    },
		    
		    // 清除提示信息
		    clearAlert() {
		      this.alertMessage = '';
		    }  	   
		}
	}
</script>

<style>
	page {
		background: linear-gradient(135deg, #8B0000 0%, #B22222 100%);
		min-height: 100vh;
	}

	.container {
		min-height: 100vh;
		background: url('/static/background.jpg') no-repeat center center;
		background-size: cover;
		position: relative;
	}

	.container::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(139, 0, 0, 0.1);
		z-index: 1;
	}

	.container>* {
		position: relative;
		z-index: 2;
	}

	/* 导航栏样式 */
	.navbar {
		display: flex;
		background: rgba(255, 255, 255, 0.95);
		backdrop-filter: blur(10px);
		padding: 20rpx;
		border-bottom: 4px solid #2E8B57;
	}

	.nav-item {
		flex: 1;
		text-align: center;
		padding: 20rpx;
		font-size: 28rpx;
		color: #8B0000;
		font-weight: bold;
		transition: all 0.3s;
		border-radius: 10rpx;
		margin: 0 10rpx;
	}

	.nav-item.active {
		background: #8B0000;
		color: white;
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(139, 0, 0, 0.3);
	}

	/* 页面通用样式 */
	.page {
		padding: 30rpx;
		min-height: calc(100vh - 120rpx);
	}

	.section-title {
		font-size: 70rpx;
		color: #0000ff;
		font-weight: Bold;
		text-align: center;
		margin: 40rpx 0;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
		background: linear-gradient(45deg, #8a8a00, #000000);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		padding: 20rpx;
	}

	/* 首页样式 */
	.hero-section {
		text-align: center;
		padding: 80rpx 0;
		background: rgba(255, 255, 255, 0.9);
		border-radius: 20rpx;
		margin-bottom: 40rpx;
		box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
	}

	.hero-title {
		font-size: 40rpx;
		color: #aa0000;
		font-weight: bolder;
		margin-bottom: 100rpx;
	}

	.hero-subtitle {
		font-size: 40rpx;
		color: #005500;
	}

	.intro-content {
		background: rgba(255, 255, 255, 0.9);
		padding: 50rpx;
		border-radius: 15rpx;
		line-height: 2;
		margin-bottom: 100rpx;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.intro-content p {
		margin-bottom: 100rpx;
		font-size: 40rpx;
		color: #000000;
	}

	.stats-grid {
		display: flex;
		justify-content: space-around;
		margin-top: 40rpx;
	}

	.stat-item {
		text-align: center;
		background: rgba(255, 255, 255, 0.9);
		padding: 30rpx;
		border-radius: 15rpx;
		flex: 1;
		margin: 0 15rpx;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
	}

	.stat-number {
		font-size: 70rpx;
		color: #8B0000;
		font-weight: bold;
		margin-bottom: 10rpx;
	}

	.stat-label {
		font-size: 30rpx;
		color: #2E8B57;
	}
	
    .container {
      width: 100%;
      background-color: white;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
      margin: 20px 0;
    }
    
    .sand-story-section {
      border-bottom: 1px solid #eaeaea;
    }
    
    .sand-story-section:last-child {
      border-bottom: none;
    }
    
    .story-title {
      background-color: #2e7d32;
      color: white;
      padding: 15px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      transition: background-color 0.3s;
    }
    
    .story-title:active {
      background-color: #1b5e20;
    }
    
    .title-text {
      font-size: 16px;
      font-weight: 600;
    }
    
    .icon {
      font-size: 14px;
      transition: transform 0.3s;
    }
    
    .icon.rotate {
      transform: rotate(180deg);
    }
    
    .story-content {
      padding: 0 30rpx;
      max-height: 0;
      overflow: hidden;
	  border-radius:8rpx;
      transition: all 0.3s ease;
	  transform:translateY(-10rpx);
      background-color: #f9f9f9;
    }
    
    .story-content.active {
      opacity:1;
	  border:1rpx solid;
	  transform:translateY(0);
	  margin-top:-5rpx;
	  margin-bottom:20rpx;
	  padding: 20rpx;
      max-height: 1000rpx;
    }
    
    .story-paragraph {
      display: block;
      margin-bottom: 15px;
      text-indent: 2em;
      line-height: 1.8;
      font-size: 14px;
      color: #333;
    }
    
    .story-paragraph:last-child {
      margin-bottom: 0;
    }
    
    .highlight {
      background-color: #e8f5e9;
      padding: 10px;
      border-left: 4px solid #4caf50;
      margin: 15px 0;
    }
    
    .highlight-text {
      font-size: 14px;
      line-height: 1.6;
      color: #2e7d32;
      font-weight: 500;
    }
    
	/* 英雄页面样式 */
	.heroes-scroll {
		height: calc(100vh - 200rpx);
	}

	.heroes-grid {
		display: grid;
		gap: 30rpx;
	}

	.hero-card {
		background: rgba(255, 255, 255, 0.95);
		border-radius: 20rpx;
		padding: 25rpx;
		display: flex;
		align-items: center;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
		transition: transform 0.3s;
	}

	.hero-card:active {
		transform: scale(0.95);
	}

	.hero-avatar {
		width: 120rpx;
		height: 120rpx;
		border-radius: 50%;
		margin-right: 30rpx;
		border: 3px solid #8B0000;
	}

	.hero-info {
		flex: 2;
	}

	.hero-name {
		font-size: 32rpx;
		color: #8B0000;
		font-weight: bold;
		margin-bottom: 10rpx;
	}

	.hero-title {
		font-size: 24rpx;
		color: #2E8B57;
		margin-bottom: 10rpx;
	}

	.hero-desc {
		font-size: 26rpx;
		color: #666;
	}

	/* 时间线样式 */
	.timeline {
		position: relative;
		padding: 40rpx 0;
	}

	.timeline::before {
		content: '';
		position: absolute;
		left: 50%;
		top: 0;
		bottom: 0;
		width: 4px;
		background: linear-gradient(to bottom, #8B0000, #2E8B57);
		transform: translateX(-50%);
	}

	.timeline-item {
		margin-bottom: 60rpx;
		position: relative;
	}

	.timeline-item::before {
		content: '';
		position: absolute;
		width: 20rpx;
		height: 20rpx;
		border-radius: 50%;
		background: #8B0000;
		top: 50%;
		transform: translateY(-50%);
		z-index: 2;
	}

	.timeline-item.left::before {
		left: 50%;
		margin-left: -10rpx;
	}

	.timeline-item.right::before {
		left: 50%;
		margin-left: -10rpx;
	}

	.timeline-content {
		background: rgba(255, 255, 255, 0.95);
		padding: 30rpx;
		border-radius: 15rpx;
		width: 45%;
		box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
	}

	.timeline-item.left .timeline-content {
		margin-right: auto;
		margin-left: 55%;
	}

	.timeline-item.right .timeline-content {
		margin-left: auto;
		margin-right: 55%;
	}

	.timeline-year {
		font-size: 28rpx;
		color: #8B0000;
		font-weight: bold;
		margin-bottom: 10rpx;
	}

	.timeline-event {
		font-size: 26rpx;
		color: #333;
		line-height: 1.6;
	}

	/* 留言板样式 */
	.message-input {
		background: rgba(255, 255, 255, 0.95);
		padding: 30rpx;
		border-radius: 20rpx;
		margin-bottom: 40rpx;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.message-textarea {
		width: 100%;
		height: 200rpx;
		background: #f5f5f5;
		border-radius: 10rpx;
		padding: 20rpx;
		font-size: 28rpx;
		margin-bottom: 30rpx;
		border: 1px solid #ddd;
	}

	.submit-btn {
		background: linear-gradient(45deg, #8B0000, #B22222);
		color: white;
		border: none;
		border-radius: 10rpx;
		padding: 20rpx;
		font-size: 28rpx;
	}

	.messages-list {
		max-height: 600rpx;
		overflow-y: auto;
	}

	.message-item {
		background: rgba(255, 255, 255, 0.95);
		padding: 30rpx;
		border-radius: 15rpx;
		margin-bottom: 20rpx;
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
	}

	.message-content {
		font-size: 28rpx;
		color: #333;
		line-height: 1.6;
		margin-bottom: 15rpx;
	}

	.message-time {
		font-size: 22rpx;
		color: #999;
		text-align: right;
	}

	/* 关于页面样式 */
	.about-content {
		background: rgba(255, 255, 255, 0.95);
		padding: 40rpx;
		border-radius: 20rpx;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}

	.about-section {
		margin-bottom: 40rpx;
	}

	.about-subtitle {
		font-size: 32rpx;
		color: #8B0000;
		font-weight: bold;
		margin-bottom: 20rpx;
		border-left: 4px solid #2E8B57;
		padding-left: 20rpx;
	}

	.about-content p {
		font-size: 28rpx;
		color: #333;
		line-height: 1.8;
		margin-bottom: 20rpx;
	}

	.qa-item {
		background: #f9f9f9;
		padding: 30rpx;
		border-radius: 10rpx;
		margin-bottom: 20rpx;
	}

	.question {
		font-size: 28rpx;
		color: #8B0000;
		font-weight: bold;
		margin-bottom: 15rpx;
	}

	.answer {
		font-size: 26rpx;
		color: #666;
		line-height: 1.6;
	}

	/* 弹窗样式 */
	.modal {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
	}

	.modal-content {
		background: white;
		border-radius: 150rpx;
		height:800rpx;
		padding: 15px;
	}

	.modal-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 30rpx;
		border-bottom: 1px solid #eee;
	}

	.modal-title {
		font-size: 50rpx;
		color: #8B0000;
		font-weight: bold;
	}

	.modal-close {
		font-size: 40rpx;
		color: #999;
		cursor: pointer;
	}

	.modal-body {
		padding: 60rpx;
	}

	.modal-avatar {
		width:300rpx;
		height: 300rpx;
		border-radius: 50%;
		display: block;
		margin: 0 auto 30rpx;
		border: 3px solid #8B0000;
	}

	.hero-detail {
		font-size: 28rpx;
		line-height: 1.3;
	}

	.detail-item {
		margin-bottom: 20rpx;
		color: #333;
	}

	/* 响应式设计 */
	@media (max-width: 750rpx) {
		.stats-grid {
			flex-direction: column;
		}

		.stat-item {
			margin: 15rpx 0;
		}

		.timeline-content {
			width: 80%;
		}

		.timeline-item.left .timeline-content {
			margin-left: 20%;
		}

		.timeline-item.right .timeline-content {
			margin-right: 20%;
		}
	}
	/*首页新增故事板块*/
	.sand-stories-section {
	  margin-top: 40rpx;
	}
	
	.stories-container {
	  background: rgba(255, 255, 255, 0.95);
	  border-radius: 20rpx;
	  overflow: hidden;
	  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
	}
	
	.story-item {
	  border-bottom: 1px solid #eaeaea;
	}
	
	.story-item:last-child {
	  border-bottom: none;
	}
	
	.story-header {
	  background: linear-gradient(45deg, #8B0000, #B22222);
	  color: white;
	  padding: 25rpx 30rpx;
	  display: flex;
	  justify-content: space-between;
	  align-items: center;
	  cursor: pointer;
	  transition: all 0.3s;
	}
	
	.story-header:active {
	  background: linear-gradient(45deg, #6A0000, #8B0000);
	  transform: scale(0.98);
	}
	
	.story-title {
	  font-size: 32rpx;
	  font-weight: bold;
	}
	
	.story-icon {
	  font-size: 24rpx;
	  transition: transform 0.3s ease;
	}
	
	.story-icon.rotated {
	  transform: rotate(180deg);
	}
	
	.story-content {
	  max-height: 0;
	  overflow: hidden;
	  transition: all 0.3s ease;
	  background: #f9f9f9;
	}
	
	.story-content.open {
	  max-height: 1000rpx;
	  padding: 30rpx;
	}
	
	.story-text {
	  font-size: 28rpx;
	  line-height: 1.8;
	  color: #333;
	  display: block;
	  text-indent: 2em;
	}
	
	/*用户登录板块*/
	
	
	.header {
	  display: flex;
	  justify-content: space-between;
	  align-items: center;
	  background: rgba(255, 255, 255, 0.95);
	  padding: 20rpx 30rpx;
	  border-radius: 15rpx;
	  margin-bottom: 30rpx;
	  box-shadow: 0 5rpx 15rpx rgba(0, 0, 0, 0.1);
	}
	
	.logo {
	  display: flex;
	  align-items: center;
	}
	
	.logo .icon {
	  font-size: 40rpx;
	  margin-right: 15rpx;
	}
	
	.logo .title {
	  font-size: 36rpx;
	  font-weight: bold;
	  color: #333;
	}
	
	.user-info {
	  display: flex;
	  align-items: center;
	}
	
	.guest-info {
	  display: flex;
	  align-items: center;
	}
	
	.guest-info text {
	  margin-right: 20rpx;
	  color: #666;
	}
	
	.logged-user-info {
	  display: flex;
	  align-items: center;
	}
	
	.avatar {
	  width: 70rpx;
	  height: 70rpx;
	  border-radius: 50%;
	  background: #4a6ee0;
	  display: flex;
	  align-items: center;
	  justify-content: center;
	  color: white;
	  font-weight: bold;
	  margin-right: 15rpx;
	}
	
	.user-details {
	  display: flex;
	  flex-direction: column;
	  margin-right: 20rpx;
	}
	
	.username {
	  font-weight: 500;
	  margin-bottom: 5rpx;
	}
	
	.admin-badge {
	  background: #ff6b6b;
	  color: white;
	  padding: 5rpx 10rpx;
	  border-radius: 10rpx;
	  font-size: 20rpx;
	}
	
	.login-btn, .logout-btn, .prompt-login-btn {
	  background: #4a6ee0;
	  color: white;
	  border: none;
	  border-radius: 10rpx;
	  padding: 12rpx 24rpx;
	  font-size: 28rpx;
	}
	
	.logout-btn {
	  background: #ff6b6b;
	}
	
	/* 主要内容区域 */
	.main-content {
	 
	  padding: 30rpx;
	  box-shadow: 0 5rpx 15rpx rgba(0, 0, 0, 0.1);
	}
	
	.message-input-area {
	  margin-bottom: 40rpx;
	}
	
	.login-prompt {
	  background: #fff3cd;
	  border: 1rpx solid #ffeaa7;
	  border-radius: 10rpx;
	  padding: 20rpx;
	  text-align: center;
	  margin-bottom: 20rpx;
	  color: #856404;
	}
	
	.login-prompt text {
	  margin-right: 20rpx;
	}
	
	.message-textarea {
	  background: #ffffff;
	  border: 1rpx solid ;
	  border-radius: 10rpx;
	  padding: 20rpx;
	  margin-bottom: 20rpx;
	}
	
	.submit-btn {
	  background: #4a6ee0;
	  color: white;
	  border: none;
	  border-radius: 10rpx;
	  padding: 20rpx 0;
	  width: 100%;
	  font-size: 32rpx;
	}
	
	.submit-btn:disabled {
	  background: #ccc;
	}
	
	/* 留言列表 */
	.messages-container {
	  border-top: 1rpx solid #eee;
	  padding-top: 30rpx;
	}
	
	.messages-title {
	  font-size: 32rpx;
	  font-weight: bold;
	  margin-bottom: 20rpx;
	  color: #333;
	}
	
	.message-item {
	  
	  border-radius: 10rpx;
	  padding: 20rpx;
	  margin-bottom: 20rpx;
	  box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.05);
	  border-left: 5rpx solid #4a6ee0;
	}
	
	.message-header {
	  display: flex;
	  justify-content: space-between;
	  margin-bottom: 15rpx;
	}
	
	.message-user {
	  display: flex;
	  align-items: center;
	}
	
	.message-user .admin-badge {
	  margin-left: 10rpx;
	}
	
	.message-time {
	  color: #888;
	  font-size: 24rpx;
	}
	
	.message-content {
	  color: #333;
	  line-height: 1.6;
	  margin-bottom: 15rpx;
	}
	
	.message-actions {
	  text-align: right;
	}
	
	.delete-btn {
	  background: #ff6b6b;
	  color: white;
	  border: none	;
	  border-radius: 10 rpx;
	  padding: 12rpx 24rpx;
	  font-size: 28rpx;
	}
	
	/* 登录模态框 */
	.modal-mask {
	  position: fixed;
	  top: 0;
	  left: 0;
	  width: 100%;
	  height: 100%;
	  background: rgba(0, 0, 0, 0.5);
	  display: flex;
	  justify-content: center;
	  align-items: center;
	  z-index: 999;
	}
	
	.modal-content {
	  
	  width: 90%;
	  max-width: 1000rpx;
	  border-radius: 15rpx;
	  padding: 30rpx;
	  box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.2);
	}
	
	.modal-header {
	  display: flex;
	  justify-content: space-between;
	  align-items: center;
	  margin-bottom: 30rpx;
	  padding-bottom: 20rpx;
	  border-bottom: 1rpx solid #eee;
	}
	
	.modal-title {
	  font-size: 36rpx;
	  font-weight: bold;
	  color: #333;
	}
	
	.close-btn {
	  font-size: 40rpx;
	  color: #888;
	  cursor: pointer;
	}
	
	.alert-message {
	  padding: 20rpx;
	  border-radius: 10rpx;
	  margin-bottom: 30rpx;
	  font-size: 28rpx;
	}
	
	.alert-message.success {
	  background: #d4edda;
	  color: #155724;
	  border: 1rpx solid #c3e6cb;
	}
	
	.alert-message.error {
	  background: #f8d7da;
	  color: #721c24;
	  border: 1rpx solid #f5c6cb;
	}
	
	.form-group {
	  margin-bottom: 30rpx;
	}
	
	.form-label {
	  display: block;
	  margin-bottom: 15rpx;
	  font-weight: 500;
	  color: #555;
	}
	
	.input-with-icon {
	  position: relative;
	}
	
	.input-icon {
	  position: absolute;
	  left: 20rpx;
	  top: 50%;
	  transform: translateY(-50%);
	  color: #888;
	}
	
	.form-input {
	  width: 100%;
	  padding: 20rpx 20rpx 20rpx 70rpx;
	  border: 1rpx solid #ddd;
	  border-radius: 10rpx;
	  font-size: 28rpx;
	}
	
	.verify-code-group {
	  display: flex;
	  gap: 15rpx;
	}
	
	.verify-input {
	  flex: 1;
	}
	
	.send-code-btn {
	  background: #4a6ee0;
	  color: white;
	  border: none;
	  border-radius: 10rpx;
	  padding: 0 30rpx;
	  white-space: nowrap;
	}
	
	.send-code-btn:disabled {
	  background: #ccc;
	}
	
	.modal-login-btn {
	  width: 100%;
	  background: linear-gradient(135deg, #4a6ee0, #6a4de0);
	  color: white;
	  border: none;
	  border-radius: 10rpx;
	  padding: 25rpx;
	  font-size: 32rpx;
	  font-weight: bold;
	  margin-top: 20rpx;
	}
	
	.login-tips {
	  margin-top: 30rpx;
	  padding: 20rpx;
	  background: #f8f9fa;
	  border-radius: 10rpx;
	  font-size: 24rpx;
	  color: #666;
	}
	
	.login-tips text {
	  display: block;
	  margin-bottom: 10rpx;
	}
</style>