<script setup>
const profile = {
  name: '张三',
  title: '软件开发工程师',
  phone: '138-0000-0000',
  email: 'zhangsan@example.com',
  location: '中国',
}

const skills = [
  '熟悉 Java / Python / JavaScript 等编程语言',
  '掌握 MySQL、Git、Linux 基础操作',
  '了解 Vue 3、Web 开发、接口调试和常见项目开发流程',
]
</script>

<template>
  <main class="resume-page">
    <section class="resume">
      <aside class="sidebar">
        <div class="avatar">{{ profile.name.slice(0, 1) }}</div>
        <h1>{{ profile.name }}</h1>
        <p class="job-title">{{ profile.title }}</p>

        <div class="contact-list">
          <p>{{ profile.phone }}</p>
          <p>{{ profile.email }}</p>
          <p>{{ profile.location }}</p>
        </div>
      </aside>

      <section class="content">
        <section class="block">
          <h2>个人简介</h2>
          <p>
            具备扎实的计算机基础和良好的学习能力，熟悉常用开发工具与团队协作流程。
            做事认真负责，沟通能力良好，能够快速适应新环境并独立完成任务。
          </p>
        </section>

        <section class="block">
          <h2>教育经历</h2>
          <div class="item">
            <div>
              <h3>XX大学</h3>
              <p>计算机科学与技术 / 本科</p>
            </div>
            <span>2020.09 - 2024.06</span>
          </div>
        </section>

        <section class="block">
          <h2>专业技能</h2>
          <ul class="skill-list">
            <li v-for="skill in skills" :key="skill">{{ skill }}</li>
          </ul>
        </section>

        <section class="block">
          <h2>项目经历</h2>
          <div class="item">
            <div>
              <h3>校园二手交易平台</h3>
              <p>
                负责用户登录、商品发布和订单管理等功能开发，参与数据库设计与接口联调，
                提升了项目开发和问题排查能力。
              </p>
            </div>
          </div>
        </section>

        <section class="block">
          <h2>自我评价</h2>
          <p>
            学习主动，执行力强，具备良好的团队合作意识。对技术保持热情，
            愿意持续提升专业能力并承担更多挑战。
          </p>
        </section>
      </section>
    </section>
  </main>
</template>
